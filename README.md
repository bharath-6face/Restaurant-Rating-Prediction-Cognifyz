# 🍽️ Restaurant Rating Prediction using Machine Learning

## 📌 Project Overview

This project was completed as part of the **Cognifyz Technologies Data Science Internship**. The objective was to analyze restaurant data, perform exploratory data analysis (EDA), engineer meaningful features, and build machine learning models to predict restaurant **Aggregate Ratings**.

The project covers the complete data science workflow, including data preprocessing, visualization, feature engineering, predictive modeling, hyperparameter tuning, and business insight generation.

---

# 🎯 Objectives

- Explore and clean restaurant data.
- Perform descriptive and geospatial analysis.
- Engineer new features to improve model performance.
- Build and compare multiple regression models.
- Optimize the best-performing model using hyperparameter tuning.
- Generate business insights through data visualization.

---

# 📂 Dataset

The dataset contains restaurant information such as:

- Restaurant Name
- Country Code
- City
- Address
- Latitude & Longitude
- Cuisines
- Average Cost for Two
- Price Range
- Table Booking
- Online Delivery
- Votes
- Aggregate Rating

---

# 📊 Project Tasks

## ✅ Level 1 – Data Exploration & Analysis

- Data Exploration
- Missing Value Analysis
- Data Type Conversion
- Descriptive Statistics
- Geospatial Analysis
- Distribution Analysis

---

## ✅ Level 2 – Feature Engineering

- Table Booking Analysis
- Online Delivery Analysis
- Price Range Analysis
- Feature Engineering
- Label Encoding
- Creation of New Features

---

## ✅ Level 3 – Machine Learning

Implemented and compared multiple regression models:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor
- Hyperparameter Tuned XGBoost

---

# 🤖 Machine Learning Performance

| Model | Accuracy (%) | R² Score |
|------------------------------|------------:|---------:|
| 🥇 XGBoost (Hyperparameter Tuned) | **95.40%** | **0.953994** |
| 🥈 Gradient Boosting Regressor | **95.25%** | **0.952547** |
| 🥉 Random Forest Regressor | **95.15%** | **0.951468** |
| XGBoost Regressor | **95.08%** | **0.950789** |
| Decision Tree Regressor | **90.55%** | **0.905474** |
| Linear Regression | **26.30%** | **0.262983** |

---

# 🔧 Advanced Machine Learning Techniques

- Hyperparameter Tuning using RandomizedSearchCV
- Cross Validation
- Feature Importance Analysis
- Correlation Analysis
- Model Performance Comparison

---

# 📈 Visualizations

The project includes:

- Histogram
- Bar Charts
- Scatter Plot
- Box Plot
- Pie Chart
- Correlation Heatmap
- Feature Importance Chart
- Machine Learning Model Comparison Chart

---

# 📊 Business Insights

- Votes were identified as the most influential feature for predicting restaurant ratings.
- Price Range showed a strong relationship with Aggregate Rating.
- Restaurants offering Online Delivery generally received better customer engagement.
- Hyperparameter Tuned XGBoost achieved the highest predictive performance.

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook
- VS Code
- Git & GitHub

---

# 📁 Project Structure

```
Restaurant-Rating-Prediction/

│── README.md
│── requirements.txt
│── Level_1.ipynb
│── Level_2.ipynb
│── Level_3.ipynb
│── Dataset.csv
│── Images/
```

---

# ▶️ How to Run

1. Clone the repository

```bash
git clone <repository-link>
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the notebooks using Jupyter Notebook or VS Code.

4. Run all cells to reproduce the analysis and results.

---

# 🚀 Future Improvements

- Deploy the trained model using Flask or Streamlit.
- Build an interactive dashboard with Power BI or Tableau.
- Experiment with additional ensemble learning algorithms.
- Perform automated feature selection and model optimization.

---

# 👨‍💻 Author

**Bharathraja**

- B.Sc. Mathematics
- Aspiring Data Analyst
- Skills: Python, SQL, Power BI, Tableau, Machine Learning

---

# 🙏 Acknowledgement

This project was completed as part of the **Cognifyz Technologies Data Science Internship Program** and demonstrates the application of data analysis and machine learning techniques to solve a real-world restaurant rating prediction problem.
