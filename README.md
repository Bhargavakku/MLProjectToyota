# Toyota Car Price Prediction

## Introduction
This project predicts the **selling price of Toyota cars** using machine learning regression models. The dataset includes features such as year, kilometers driven, fuel type, transmission type, engine size, and more.  

The project workflow covers:
- Data cleaning and preprocessing  
- Exploratory Data Analysis (EDA)  
- Feature selection and engineering  
- Model training using multiple regression algorithms  
- Model evaluation with error metrics (RMSE, MAE, R²)  
- (Optional) Deployment for interactive predictions  

---

## Objective
The goal is to build a robust model that can **accurately forecast car prices**, helping:  
- Car buyers and sellers determine fair market value  
- Dealerships optimize pricing strategies  
- Insurance and finance companies assess vehicle value for loans and coverage  

---

## Model Evaluation
The trained models were evaluated using RMSE, MAE, and R² score.  

| Model                     | R² Score | Interpretation |
|----------------------------|----------|----------------|
| Polynomial Regression      | 0.95     | Explains ~95% of variance in prices |
| Multiple Linear Regression | 0.93     | Explains ~93% of variance in prices |
| Decision Tree Regression   | 0.94     | Explains ~94% of variance in prices |
| Random Forest Regression   | 0.96     | Best model – explains ~96% of variance |

**Best Model: Random Forest Regression** — achieved the highest R² score (0.96), making it the most reliable for price prediction.  

---

## Final Summary
- Random Forest outperformed other models with strong predictive accuracy.  
- Polynomial and Decision Tree models also showed competitive results.  
- Multiple Linear Regression served as a solid baseline.  

---

## Future Work
- Implement advanced models: XGBoost, CatBoost, Gradient Boosting  
- Apply hyperparameter tuning (GridSearchCV/RandomizedSearchCV)  
- Expand features: include car condition, owner history, and location  
- Deploy as a Streamlit or Flask web app for user interaction  
- Develop a mobile version for on-the-go price predictions  

---

## Project Structure
