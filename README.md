# ❤️ Heart Disease Detection

## 📌 Project Overview

This project is a **Heart Disease Detection System** built using Python and Machine Learning. The main goal is to predict whether a patient has heart disease based on their medical data.

I used **Logistic Regression**, a supervised machine learning classification algorithm, to classify patients into two categories:
- **0:** Heart Disease
- **1:** No Heart Disease

The model achieved an accuracy of **85%** on the test dataset.

## 🛠️ Technologies & Libraries

- **Python** – Main programming language.
- **Pandas** – Data cleaning and manipulation.
- **NumPy** – Numerical computations.
- **Scikit-learn** – Data splitting, model training, and evaluation.

## ⚙️ Project Workflow

### 1. Data Cleaning
Before training the model, I prepared the dataset by:
- Checking for duplicate records and removing them.
- Checking for missing (null) values and handling them.
- Ensuring the dataset was ready for model training.

### 2. Feature Selection (X and Y)

I separated the dataset into:
- **X:** Input features (patient medical information).
- **Y:** Target variable (whether the patient has heart disease or not).

### 3. Splitting the Dataset

I used `train_test_split` from Scikit-learn to divide the dataset into training and testing sets.

The dataset was divided into:
- `X_train`: Training features.
- `X_test`: Testing features.
- `y_train`: Training labels.
- `y_test`: Testing labels.

I used a test size of **0.2 (20%)**, allowing the model to learn from 80% of the data and evaluate its performance on the remaining 20%.

### 4. Model Training – Logistic Regression

I implemented **Logistic Regression** using Scikit-learn.

The model was trained using the training dataset:

```python
model = LogisticRegression()
model.fit(X_train, y_train)
```

Logistic Regression is a supervised learning algorithm commonly used for binary classification problems.

### 5. Model Evaluation

After training, I evaluated the model using the test dataset and calculated its accuracy with `accuracy_score`.

**Model Accuracy: 85%**

```python
accuracy_score(y_test, y_pred)
```

### 6. Testing with New Data

Finally, I tested the trained model using new patient data that was not part of the original training and testing process.

The model produced very good prediction results, demonstrating how it can be used to classify new patient records.

## 🧠 Machine Learning Concepts Applied

- Supervised Machine Learning
- Binary Classification
- Logistic Regression
- Feature Selection
- Train-Test Split
- Model Training and Prediction
- Model Evaluation
- Accuracy Score
- Data Cleaning and Preprocessing

## 🎯 Project Goal

The goal of this project was to gain practical experience in building a classification model and applying machine learning techniques to a healthcare-related problem.

## 📚 What I Learned

Through this project, I gained hands-on experience in:

- Cleaning datasets and handling duplicate and missing values.
- Separating input features from target labels.
- Splitting datasets into training and testing sets.
- Training a Logistic Regression classification model.
- Evaluating model performance using accuracy.
- Making predictions on new, unseen patient data.

---
