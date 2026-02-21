![distribution of charges](https://github.com/user-attachments/assets/fd6cfce3-a7ca-47c7-abc7-84abb141d2fe)# 🏥 Medical Insurance Cost Prediction  
### Regression Modeling & Risk Factor Analysis  

Author: **Jose Serrano**  
PhD Candidate in Mathematics  
---

## 📌 Project Overview

This project analyzes a medical insurance dataset to understand the key factors driving healthcare charges and to build predictive regression models.

The workflow includes:

- Exploratory Data Analysis (EDA)
- Correlation analysis
- Log transformation of skewed target variable
- Multiple regression models
- Model evaluation and comparison
- Feature interpretation
- Residual diagnostics

The objective is to determine which variables most strongly impact medical charges and to compare linear vs ensemble approaches.

---

## 📊 Exploratory Data Analysis

### 🔹 Correlation Matrix

Key correlations with medical charges:

- **Age** → 0.30 (moderate positive correlation)
- **BMI** → 0.20 (weak-moderate positive correlation)
- **Children** → 0.068 (very weak)

- 

![correlation matrix](https://github.com/user-attachments/assets/3da69fcd-78b7-48a7-b6d3-96f9ce4a1bd8)

Age shows the strongest linear relationship among numeric features.
---

### 🔹 Distribution of Charges

![distribution of charges](https://github.com/user-attachments/assets/9074cecc-1c0b-48b8-a531-d189f4af7ae7)

- The original distribution of charges is **right-skewed**
- High-cost outliers significantly impact variance
To address skewness:
- A **log transformation** was applied
- The transformed distribution is approximately normal

This significantly improved model stability and performance.

---

### 🔹 Smoking Impact (Boxplot Analysis)

Smoking status is the **most influential categorical variable**:

![smoker](https://github.com/user-attachments/assets/3c8d2f47-5e88-490c-a875-75ea2de28c93)

- Smokers show dramatically higher median and spread of charges
- Non-smokers cluster at much lower cost levels
- Clear separation between groups

This indicates smoking is a primary cost driver.

---

## 🤖 Models Implemented

All models were evaluated using:

- R²
- RMSE
- MAE

---

### 1️⃣ Linear Regression

R²: **0.8404**  
RMSE: 0.3788  
MAE: 0.2321  

Strong baseline performance after log transformation.

---

### 2️⃣ Ridge Regression

R²: **0.8403**  
RMSE: 0.3789  
MAE: 0.2325  

Very similar to Linear Regression.  
Regularization did not significantly improve performance.

---

### 3️⃣ Lasso Regression

R²: **0.8310**  
RMSE: 0.3898  
MAE: 0.2438  

Slightly worse performance.  
Feature shrinkage had limited benefit in this dataset.

---

### 4️⃣ Random Forest Regressor ⭐ (Best Model)

R²: **0.8484**  
RMSE: **0.3692**  
MAE: **0.1916**

Best overall performance.

The ensemble model captures nonlinear relationships and interactions more effectively than linear models.

---

## 🧠 Feature Interpretation (Linear Model)

![lrc](https://github.com/user-attachments/assets/83d9ebba-249d-4eda-af2f-46f442bf3707)

Most influential variables:

1. **Age**
2. **Smoking (binary)**
3. **Children**
4. **BMI**

Smoking and age have the strongest positive coefficients.

Regional variables and sex have minimal impact.

---

## 📉 Residual Analysis

![residual](https://github.com/user-attachments/assets/ecc1b362-7d28-4d17-998d-3dde2ec48201)

The residual plot shows:

- Residuals centered around zero
- Slight heteroscedasticity at higher predicted values
- No severe structural bias

Model assumptions are reasonably satisfied after log transformation.

---

## 🔎 Key Insights & Conclusions

### 🔥 1. Smoking is the strongest cost driver
There is a clear structural cost difference between smokers and non-smokers.

---

### 📈 2. Age significantly increases insurance costs
Medical expenses grow progressively with age.

---

### ⚖️ 3. BMI has moderate influence
Higher BMI contributes to higher expected charges but less than smoking.

---

### 👶 4. Number of children has minor impact
Effect is statistically small relative to other variables.

---

### 🧠 5. Log transformation was crucial
Without it:
- Distribution was highly skewed
- Model performance would degrade
- Residual variance would increase

---

### 🌲 6. Random Forest outperformed linear models
Nonlinear relationships and interactions improve predictive accuracy.

However:
- Linear models still explain over 84% of variance
- The dataset is largely structured and predictable

---

## 🏁 Final Performance Comparison

| Model              | R²     | RMSE  | MAE   |
|--------------------|--------|-------|-------|
| Linear Regression  | 0.8404 | 0.3788| 0.2321|
| Ridge Regression   | 0.8403 | 0.3789| 0.2325|
| Lasso Regression   | 0.8310 | 0.3898| 0.2438|
| Random Forest ⭐   | 0.8484 | 0.3692| 0.1916|

---

## 🚀 Technical Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📌 Final Remarks

This project demonstrates:

- Proper EDA workflow
- Feature engineering (log transformation)
- Regularized regression
- Ensemble modeling
- Model diagnostics
- Interpretability

It combines statistical reasoning with machine learning techniques to produce robust and interpretable predictive models.
