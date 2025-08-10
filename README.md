<h1><strong><u>Credit Default Prediction using LightGBM</u></strong></h1>

<h2><strong><u>Introduction</u></strong></h2>
The goal of this project is to predict whether a loan applicant will default on their loan.  
Accurately predicting defaults helps financial institutions reduce risk and make better lending decisions.

<h2><strong><u>About Dataset</u></strong></h2>
I used the **Home Credit Default Risk** dataset from Kaggle.  
It contains rich customer information like:

- Loan amounts  
- Applicant’s age  
- Employment status  
- Credit history  

The target is binary:  
- **1 → Defaulted**  
- **0 → Paid back**  

<h2><strong><u>How I Built It</u></strong></h2>

**1. Understanding and Preparing Data**  
- Cleaned missing values and prepared features for training.  
- Used Stratified K-Fold so the default ratio stays consistent in each fold.  

**2. Choosing the Model**  
- Picked LightGBM for its speed and high accuracy in tabular datasets.  
- Tuned parameters like `num_leaves`, `max_depth`, and `learning_rate` to improve AUC.  

**3. Evaluating the Model**  
- Measured performance using AUC score across all folds.  
- Used a calibration curve to check if predicted probabilities match actual outcomes.  

**4. Making the Model Explainable**  
- Used SHAP values to see which features were most influential in predictions.  

<h2><strong><u>Why This Project Stands Out</u></strong></h2>

1. **Real-world application** — The same methods are used in actual banking risk assessment systems.  
2. **Model interpretability** — Not just a “black box”, but explainable with SHAP.  
3. **Validation done right** — Used cross-validation for a fair performance estimate.  
4. **Probability calibration** — Ensured model probabilities match reality, which is important for decision-making.  

<h2><strong><u>New Things I Learned</u></strong></h2>
While doing this project, I learned several new concepts and tools:

- **LightGBM** → A fast and efficient gradient boosting algorithm.  
- **Optuna** → A library for automated hyperparameter tuning (tested but not fully used in final model).  
- **SHAP** → A technique to explain model predictions and find the most important features.  
