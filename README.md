# Safaricom Customer Churn Prediction Using Machine Learning

## Project Overview

This project simulates a real-world customer churn prediction system for Safaricom subscribers using Machine Learning. The goal is to identify customers who are likely to stop using telecom services based on their usage behavior, billing patterns, network complaints, and customer support interactions.

Customer churn prediction is one of the most important applications of data science in the telecommunications industry because retaining existing customers is more cost-effective than acquiring new ones.

This project demonstrates the complete machine learning workflow including:

* Data generation
* Data cleaning
* Exploratory Data Analysis (EDA)
* Feature engineering
* Model training
* Model evaluation
* Business insights generation

---

# Business Problem

Telecommunication companies such as Safaricom lose revenue when subscribers leave their network. By predicting churn early, the company can:

* Improve customer retention
* Reduce revenue loss
* Improve customer satisfaction
* Target high-risk customers with promotions and loyalty programs

---

# Dataset Features

The project uses a simulated Kenyan telecom dataset with realistic Safaricom-style features:

| Feature                | Description                          |
| ---------------------- | ------------------------------------ |
| Customer_ID            | Unique customer identifier           |
| County                 | Kenyan county of residence           |
| Gender                 | Customer gender                      |
| Age                    | Customer age                         |
| Tenure_Months          | Duration on Safaricom network        |
| Monthly_Usage_GB       | Monthly internet usage               |
| Monthly_Call_Minutes   | Monthly call usage                   |
| Monthly_SMS            | Monthly SMS count                    |
| M_Pesa_Transactions    | Monthly M-Pesa transaction count     |
| Monthly_Bill_KES       | Monthly spending in Kenyan shillings |
| Customer_Service_Calls | Number of support calls              |
| Network_Complaints     | Number of network complaints         |
| Device_Type            | Smartphone or Feature Phone          |
| Subscription_Type      | Prepaid or Postpaid                  |
| Churn                  | Target variable (0 = No, 1 = Yes)    |

---

# Technologies Used

## Programming Language

* Python

## Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

# Machine Learning Models Used

The following classification algorithms were implemented and compared:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

---

# Project Workflow

## 1. Data Generation

A realistic Safaricom-style dataset was simulated using NumPy and Pandas.

## 2. Data Cleaning

* Missing value checks
* Handling invalid values
* Data consistency checks

## 3. Exploratory Data Analysis (EDA)

Visualizations included:

* Churn distribution
* County subscriber distribution
* Monthly bill analysis
* Network complaint analysis
* Correlation heatmaps

## 4. Data Preprocessing

* Label Encoding
* Feature Scaling
* Train-Test Split

## 5. Model Training

Multiple machine learning models were trained on the processed dataset.

## 6. Model Evaluation

Performance metrics used:

* Accuracy Score
* ROC-AUC Score
* Confusion Matrix
* Classification Report

## 7. Business Insights

The project generated actionable business insights from model outputs and customer behavior patterns.

---

# Key Findings

* Customers with many network complaints are more likely to churn.
* Customers making fewer M-Pesa transactions show higher churn risk.
* Long-term customers are less likely to leave the network.
* Frequent customer support calls are strong indicators of dissatisfaction.
* Random Forest performed best due to its ability to capture complex customer behavior patterns.

---

# Sample Visualizations

The project includes:

* Count plots
* Box plots
* Heatmaps
* ROC Curves
* Feature Importance Charts

---

# How to Run the Project

## Step 1 — Clone the Repository

```bash
git clone https://github.com/yourusername/safaricom-churn-prediction.git
```

## Step 2 — Navigate to the Project Folder

```bash
cd safaricom-churn-prediction
```

## Step 3 — Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Step 4 — Run the Project

```bash
python safaricom_churn_prediction.py
```

or open the Jupyter Notebook:

```bash
jupyter notebook
```

---

# Project Structure

```bash
safaricom-churn-prediction/
│
├── safaricom_churn_prediction.py
├── safaricom_customer_churn_dataset.csv
├── README.md
└── visualizations/
```

---

# Future Improvements

Possible upgrades for the project:

* XGBoost implementation
* Hyperparameter tuning
* SHAP Explainability
* Streamlit deployment
* Power BI Dashboard
* Deep Learning models
* Real telecom datasets
* Customer segmentation clustering

---

# Skills Demonstrated

This project demonstrates practical skills in:

* Data Science
* Machine Learning
* Exploratory Data Analysis
* Data Visualization
* Feature Engineering
* Model Evaluation
* Business Intelligence

---

# Author

Alex Thuku

Data Science & Machine Learning Enthusiast

