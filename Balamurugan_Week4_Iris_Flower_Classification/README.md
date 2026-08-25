# SystemTron Data Science Internship - Week 4

## Iris Flower Classification 🌸

### 📌 Overview

This project is part of my **Week 4 Data Science Internship task at SystemTron**.

The objective of this project is to build a machine learning classification model that can classify Iris flowers into their respective species based on sepal and petal measurements.

The three Iris species included in the dataset are:

- Iris-setosa
- Iris-versicolor
- Iris-virginica

## 🎯 Objective

The main objective is to train machine learning classification models using the Iris dataset and accurately predict the species of an Iris flower based on its measurements.

## 📊 Dataset

**Dataset Name:** Iris Flower Dataset

**File:** `IRIS.csv`

The dataset contains 150 Iris flower samples with four numerical features and one target variable.

### Features

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### Target

`species`

The target contains three classes:

- Iris-setosa
- Iris-versicolor
- Iris-virginica

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

## 🔄 Project Workflow

1. Loaded the Iris dataset.
2. Inspected the dataset structure.
3. Checked data types.
4. Checked missing values.
5. Checked duplicate records.
6. Performed statistical analysis.
7. Analyzed species distribution.
8. Visualized feature distributions.
9. Created species-wise boxplots.
10. Performed pairwise feature analysis.
11. Created a correlation heatmap.
12. Separated features and target variable.
13. Encoded the target classes.
14. Split the dataset into training and testing data.
15. Standardized numerical features.
16. Built classification models.
17. Evaluated model performance.
18. Compared model accuracies.
19. Created confusion matrices.
20. Predicted the species of a sample Iris flower.

## 🤖 Machine Learning Models

The following classification algorithms were implemented:

### 1. Logistic Regression

Used as a baseline classification model for predicting the three Iris species.

### 2. K-Nearest Neighbors

KNN was used to classify flowers based on the similarity between their measurements.

### 3. Decision Tree

A Decision Tree classifier was implemented to learn decision rules from the flower measurements.

## 📈 Model Evaluation

The models were evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

The accuracy of all three models was compared to identify the best-performing model.

## 📊 Exploratory Data Analysis

The following visualizations were created:

- Species distribution
- Feature distributions
- Species-wise boxplots
- Pairplot
- Correlation heatmap
- Model accuracy comparison
- Confusion matrix

## 🔮 Sample Prediction

A sample Iris flower measurement was provided to the trained model to demonstrate how the model predicts the corresponding species.

## ✅ Outcome

The project successfully demonstrates how machine learning classification techniques can be used to classify Iris flowers based on their sepal and petal measurements.

This task provided practical experience in:

- Data preprocessing
- Exploratory Data Analysis
- Feature scaling
- Classification algorithms
- Model evaluation
- Data visualization
- Making predictions using machine learning

## 📁 Project Files

```text
SystemTron_Datascience_Week4/
│
├── Week4_Iris_Flower_Classification.ipynb
├── IRIS.csv
└── README.md
