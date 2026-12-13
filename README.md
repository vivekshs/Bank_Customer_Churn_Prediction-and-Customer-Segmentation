# 🏦 Bank Customer Churn Prediction & Customer Segmentation Analysis

## 📌 Project Overview

Customer churn is one of the major challenges faced by the banking industry. Understanding why customers leave helps banks improve customer retention and develop better business strategies.

This project focuses on analyzing banking customer data to identify patterns and factors associated with customer churn. It includes data cleaning, exploratory data analysis (EDA), customer segmentation, and preparation for machine learning.

## 🎯 Project Objectives

- Perform data cleaning and preprocessing.
- Conduct exploratory data analysis (EDA).
- Identify customer behavior and churn patterns.
- Analyze churn across demographic and banking-related features.
- Perform customer segmentation.
- Analyze relationships between numerical features.
- Investigate multicollinearity among independent variables.
- Prepare data for machine learning models.

## 📊 Dataset Information

- **Total Records:** 10,000
- **Original Features:** 12
- **Target Variable:** `churn`

### Features Description

| Feature | Description |
|---|---|
| customer_id | Unique customer identifier |
| credit_score | Customer's credit score |
| country | Customer's country |
| gender | Customer's gender |
| age | Customer's age |
| tenure | Number of years with the bank |
| balance | Customer's bank account balance |
| products_number | Number of bank products |
| credit_card | Whether the customer owns a credit card |
| active_member | Whether the customer is an active member |
| estimated_salary | Customer's estimated salary |
| churn | Whether the customer left the bank |

**Target Variable:**
- `0` – Customer retained
- `1` – Customer churned

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔍 Project Workflow

### 1. Data Understanding & Cleaning

- Inspected dataset structure, dimensions, and data types.
- Checked missing values and duplicate records.
- Examined unique categorical values.
- Checked inconsistent categorical values and unwanted whitespace.
- Reviewed numerical and categorical feature types.
- Created an additional `Age_category` feature for customer segmentation.

### 2. Exploratory Data Analysis (EDA)

**Univariate Analysis**
- Distribution analysis using histograms.
- Outlier detection using boxplots and IQR.
- Skewness and kurtosis analysis.
- Frequency distribution of categorical variables.

**Bivariate Analysis**
- Analyzed customer churn across country and gender.
- Examined numerical features against churn.
- Compared customer retention and churn percentages.

**Multivariate Analysis**
- Explored relationships among multiple features.
- Used correlation heatmaps.
- Investigated relationships between numerical and categorical variables.

### 3. Customer Segmentation

Analyzed customer churn across:
- Country
- Gender
- Age Groups

Calculated:
- Total Customers
- Churned Customers
- Churn Rate
- Retained Customers
- Retention Percentage

### 4. Correlation & Multicollinearity Analysis

- Used Pearson correlation to analyze relationships between numerical features.
- Investigated the relationship between `balance` and `products_number`.
- Used Variance Inflation Factor (VIF) to check multicollinearity.

## 📈 Key Findings & Business Insights

### 1. Country-wise Churn Analysis

| Country | Total Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| France | 5,014 | 810 | 16.15% |
| Germany | 2,509 | 814 | 32.44% |
| Spain | 2,477 | 413 | 16.67% |

**Insight:** Germany has the highest churn rate (32.44%) among the three countries, indicating a potential customer retention issue that requires further investigation.

### 2. Age-wise Churn Analysis

| Age Group | Total Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| Young | 1,968 | 148 | 7.52% |
| Middle Age | 6,771 | 1,326 | 19.58% |
| Old | 1,261 | 563 | 44.65% |

**Insight:** Older customers have a significantly higher churn rate compared to younger customers. The Old age group has the highest churn rate at 44.65%.

### 3. Gender-wise Churn Analysis

| Gender | Total Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| Female | 4,543 | 1,139 | 25.07% |
| Male | 5,457 | 898 | 16.46% |

**Insight:** Female customers show a higher churn rate than male customers in this dataset.

### 4. Balance & Products Relationship

- Pearson correlation: **-0.304**
- Indicates a moderate negative relationship between balance and number of products.
- VIF values were approximately between 1.00 and 1.10, indicating no concerning multicollinearity among the numerical predictors examined.

### 5. Zero Balance Customers

- Approximately 36.17% of customers have a zero account balance.
- This segment requires further investigation to understand its relationship with customer activity, product ownership, and churn.

## 💡 Business Recommendations

Based on the exploratory findings:

- Investigate the reasons behind the higher churn rate in Germany.
- Develop customer retention strategies for older customer segments.
- Understand the differences in churn behavior across gender groups.
- Analyze zero-balance customers to identify potential retention opportunities.
- Use predictive modeling to identify customers who are more likely to churn.

*These are exploratory insights and do not establish causal relationships.*


## 🚀 Future Work

- Perform statistical hypothesis testing to validate the relationships identified during EDA.
- Build baseline machine learning classification models.
- Train and compare multiple algorithms such as Logistic Regression, Decision Tree, Random Forest, XGBoost, and other suitable classifiers.
- Handle class imbalance using appropriate techniques if required.
- Perform hyperparameter tuning to optimize model performance.
- Evaluate models using Accuracy, Precision, Recall, F1-score, ROC-AUC, and Confusion Matrix.
- Perform feature importance analysis to identify the key factors influencing customer churn.
- Apply model explainability techniques such as SHAP to interpret predictions.
- Deploy the best-performing model using Streamlit.
- Build an interactive dashboard to visualize customer churn insights and predictions.


## 👨‍💻 Author

**Vivek Sharma**

- GitHub: [vivekshs](https://github.com/vivekshs)
- LinkedIn: [Vivek Sharma](https://www.linkedin.com/in/vivek-sharma-b369b73b0/)

---

⭐ If you find this project interesting, feel free to explore the repository!
