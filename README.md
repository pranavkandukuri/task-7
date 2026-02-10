# task-7
AI & ML Internship – Task 7
Logistic Regression – Titanic Survival Prediction
1. Introduction

Titanic Survival Prediction is a binary classification problem where the goal is to predict whether a passenger survived or not based on passenger information such as age, gender, fare, and class.

In this task, Logistic Regression is used because it is well-suited for binary outcome prediction.

2. Tools Used

Python

Pandas

Scikit-learn

Matplotlib / Seaborn

3. Dataset

Primary Dataset: Kaggle Titanic Dataset

Alternative Dataset: Seaborn Titanic dataset (load_dataset('titanic'))

Important Columns:

Survived (Target variable)

Age

Sex

Fare

Pclass

Embarked

4. Problem Statement

To predict whether a passenger survived the Titanic disaster using machine learning.

5. Data Loading

Titanic dataset is loaded using Pandas

Initial inspection is done to understand:

data types

missing values

important features

6. Handling Missing Values

Age → filled using median

Embarked → filled using mode

Reason:
Missing values can affect model performance and must be handled before training.

7. Removing Unnecessary Columns

Columns such as:

PassengerId

Name

Ticket

Cabin

are removed because they do not significantly help in prediction.

8. Encoding Categorical Variables

Categorical features like:

Sex

Embarked

are converted into numerical form using One-Hot Encoding.

9. Feature Scaling

Numerical features such as:

Age

Fare

are scaled using StandardScaler.

Reason:
Scaling improves stability and convergence of Logistic Regression.

10. Train–Test Split

Dataset is split into:

Training set

Testing set

Class distribution is kept similar in both sets

11. Model Training

Logistic Regression model is trained using training data

Predictions are generated on test data

12. Model Evaluation Metrics

The model is evaluated using:

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

13. Confusion Matrix

Confusion matrix shows:

True Positives

True Negatives

False Positives

False Negatives

It helps understand classification errors clearly.

14. ROC Curve and AUC

ROC Curve plots True Positive Rate vs False Positive Rate

AUC (Area Under Curve) measures overall model performance

Higher AUC → Better model

15. Deliverables

Jupyter Notebook

Confusion matrix image

ROC curve with AUC score

16. Final Outcome

Learned binary classification

Understood Logistic Regression

Gained experience in model evaluation

Learned importance of ROC-AUC
