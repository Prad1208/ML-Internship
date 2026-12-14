# Week 3 – Train Two Models 🤖

## 📌 Internship
**Yuva Intern – Machine Learning Winter Internship**

**Week:** 3  
**Topic:** Train Two Models  
**Dataset:** Titanic Dataset

## 🎯 Objective

The objective of Week 3 is to build, train, evaluate, and compare two Machine Learning classification models using Python and Scikit-learn.

In this project, we use the Titanic dataset to predict whether a passenger survived or not based on passenger information.

## 📂 Dataset Description

The Titanic dataset contains information about passengers, including:

- Passenger Class (`Pclass`)
- Sex (`Sex`)
- Age (`Age`)
- Fare (`Fare`)
- Number of Siblings/Spouses (`SibSp`)
- Survival Status (`Survived`)

**Target Variable:**
- `0` – Did not survive
- `1` – Survived

## 🛠️ Technologies & Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib (if required for visualization)

## ⚙️ Project Workflow

### 1. Data Loading
- Load the Titanic dataset using Pandas.
- Explore the dataset and inspect its structure.

### 2. Data Preprocessing
- Select five important features.
- Handle missing values in the Age column using the median.
- Convert categorical Sex values into numerical values.
- Apply StandardScaler to numerical features.

### 3. Train-Test Split
Divide the dataset into:
- 80% Training Data
- 20% Testing Data

### 4. Model Training

Two classification algorithms will be implemented:

**Model 1: Logistic Regression**
- A supervised classification algorithm.
- Predicts the probability of a passenger surviving.

**Model 2: Decision Tree Classifier**
- A supervised classification algorithm.
- Makes predictions using decision-based rules.

Both models will be trained and evaluated using the same dataset split.

### 5. Model Evaluation

The models will be evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### 6. Model Comparison

The performance of Logistic Regression and Decision Tree will be compared using a results table.

The comparison will help identify which model performs better on the Titanic dataset.

## 📊 Expected Results

The final analysis will include:
- Logistic Regression evaluation results.
- Decision Tree
