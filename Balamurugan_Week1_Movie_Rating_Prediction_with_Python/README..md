# Movie Rating Prediction with Python

## 📌 Project Overview

This project focuses on predicting movie ratings using Python and machine learning regression techniques.

The project uses the **TMDB 5000 Movie Dataset** and analyzes different movie-related features to predict the `vote_average` rating.

## 🎯 Objective

The main objectives of this project are:

* Perform data inspection and preprocessing
* Handle missing values
* Perform Exploratory Data Analysis (EDA)
* Identify important features related to movie ratings
* Build a Linear Regression model
* Evaluate the model using MAE, MSE, RMSE and R² Score
* Analyze actual vs predicted ratings
* Perform residual analysis
* Analyze regression coefficients
* Compare Linear Regression with Ridge Regression

## 📊 Dataset

**Dataset:** TMDB 5000 Movie Dataset

**Dataset File:** `tmdb_5000_movies.csv`

The dataset contains movie information such as:

* Budget
* Popularity
* Revenue
* Runtime
* Vote Count
* Vote Average
* Genres
* Release Date
* Production Companies
* Languages

## 🎯 Target Variable

The target variable used for prediction is:

`vote_average`

This represents the average rating given to a movie.

## 🔑 Features Used

The following numerical features were selected for the regression models:

* `budget`
* `popularity`
* `revenue`
* `runtime`
* `vote_count`

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab
* Jupyter Notebook

## 🔄 Project Workflow

1. Load the dataset
2. Inspect dataset structure
3. Check missing values
4. Check duplicate records
5. Clean the dataset
6. Perform Exploratory Data Analysis
7. Analyze feature correlations
8. Select relevant features
9. Split the data into training and testing sets
10. Train Linear Regression model
11. Evaluate model performance
12. Perform residual analysis
13. Analyze model coefficients
14. Train Ridge Regression model
15. Compare model performance
16. Generate movie rating predictions

## 📈 Evaluation Metrics

The models are evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

A higher R² score indicates better explanatory performance, while lower MAE and RMSE indicate lower prediction error.

## 🤖 Machine Learning Models

### Linear Regression

Linear Regression is used as the primary regression model to predict movie ratings from the selected numerical features.

### Ridge Regression

Ridge Regression is implemented as a bonus model to compare its performance with standard Linear Regression.

## 📊 Visualizations

The project includes:

* Movie rating distribution
* Correlation heatmap
* Actual vs predicted ratings
* Residual plot
* Regression coefficient analysis

## 📁 Project Files

```text
SystemTron_Datascience_Week1/
│
├── Week1_Movie_Rating_Prediction.ipynb
├── tmdb_5000_movies.csv
├── movie_rating_predictions.csv
└── README.md
```

## ✅ Conclusion

This project demonstrates a complete machine learning workflow for movie rating prediction, including data preprocessing, exploratory analysis, feature selection, regression modelling and evaluation.

The performance of Linear Regression and Ridge Regression is compared using multiple evaluation metrics, and the model with the better R² score is identified as the better-performing model for this dataset.

## 👨‍💻 Author

**Balamurugan Ganesan**

Data Science Internship Project — SystemTron
