# 🛍️ Black Friday Sales - Exploratory Data Analysis & Feature Engineering

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** and **Feature Engineering** on the Black Friday Sales dataset. The objective is to clean the data, analyze customer purchasing behavior, handle missing values, encode categorical variables, and prepare the dataset for machine learning models that predict customer purchase amounts.

---

## 📊 Problem Statement

A retail company, **ABC Private Limited**, wants to understand customer purchase behavior during Black Friday sales. The company has shared purchase data for customers across different products and product categories. The goal is to analyze the dataset and prepare it for predictive modeling.

---

## 🚀 Project Workflow

- Import required libraries
- Load training and testing datasets
- Explore dataset structure
- Perform data cleaning
- Handle missing values
- Analyze categorical and numerical features
- Perform feature engineering
- Encode categorical variables
- Prepare final dataset for Machine Learning

---

## 📁 Dataset

The project uses two datasets:

- `blackFriday_train.csv`
- `blackFriday_test.csv`

Typical features include:

- User_ID
- Product_ID
- Gender
- Age
- Occupation
- City_Category
- Stay_In_Current_City_Years
- Marital_Status
- Product_Category_1
- Product_Category_2
- Product_Category_3
- Purchase (Target Variable)

---

## 🔍 Exploratory Data Analysis

The notebook includes analysis such as:

- Customer purchase distribution
- Gender-wise purchasing behavior
- Age group analysis
- Occupation-wise purchase trends
- City category analysis
- Product category distributions
- Missing value analysis
- Correlation between variables

---

## ⚙️ Feature Engineering

The following preprocessing steps are performed:

- Handling missing values
- Removing unnecessary columns
- Label Encoding
- Converting categorical features into numerical format
- Preparing train and test datasets
- Making the dataset ready for machine learning algorithms

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📂 Repository Structure

```
BlackFriday-EDA/
│
├── 2- BlackFriday EDA And Feature Engineering.ipynb
├── blackFriday_train.csv
├── blackFriday_test.csv
└── README.md
```

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/BlackFriday-EDA.git
```

2. Navigate to the project folder

```bash
cd BlackFriday-EDA
```

3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn
```

4. Open the notebook

```bash
jupyter notebook
```

5. Run all cells.

---

## 📈 Sample Insights

- Male customers tend to have higher purchase amounts than female customers.
- Purchase behavior varies significantly across different age groups.
- Missing values in product categories require preprocessing before model training.
- Feature engineering improves data quality for predictive modeling.

---

## 🎯 Future Improvements

- Build Machine Learning regression models
- Hyperparameter tuning
- Feature selection
- Model evaluation
- Deploy the prediction model using Flask or Streamlit

---

## 👨‍💻 Author

**Aryan**

If you found this project useful, consider giving it a ⭐ on GitHub!
