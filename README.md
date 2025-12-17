# Predicting-Movie-Rental-Durations
Time to apply regression skills! A DVD rental company needs a model to predict how many days customers rent DVDs, helping improve inventory planning. You test multiple regression models and recommend the best-performing one to support smarter business decisions.
🚀 Project Highlight: Predicting DVD Rental Duration Using Regression Models 🎬📊


🧠 Problem Statement

The company needed a predictive model to estimate how many days a customer rents a DVD, using historical rental data.
The goal was to build a regression model with a Mean Squared Error (MSE) of 3 or less on unseen data.

🛠️ Approach & Methodology

To solve this, I followed a structured data science workflow:

🔹 Data Preprocessing

Converted rental and return dates into datetime format

Engineered a new target feature: rental_length_days

Created dummy variables for DVD special features (Deleted Scenes & Behind the Scenes)

Prevented data leakage by excluding target-related fields from training features

🔹 Feature Engineering & Selection

Used Lasso Regression to identify the most predictive features

Reduced noise and improved model generalization

🔹 Modeling & Evaluation

Trained and tuned multiple regression models including:

Ridge Regression

Lasso Regression

Random Forest Regressor

Gradient Boosting Regressor

Applied hyperparameter tuning and cross-validation

Selected the best-performing model based on test set MSE

✅ Results

📉 Achieved a Mean Squared Error ≤ 3, meeting the business requirement
🏆 Selected and saved the best-performing regression model for deployment
📦 Enabled more accurate rental duration forecasts for smarter inventory decisions

💡 Key Takeaways

Feature engineering and leakage prevention are critical in regression problems

Lasso is highly effective for feature selection

Ensemble models can significantly improve predictive accuracy

This project strengthened my hands-on experience with regression modeling, feature selection, and real-world business problem solving using Python and scikit-learn.

📌 Tools used: Python, Pandas, NumPy, Scikit-learn

#DataScience #MachineLearning #Regression #Python #FeatureEngineering #ModelEvaluation #InventoryOptimization #LearningByDoing
