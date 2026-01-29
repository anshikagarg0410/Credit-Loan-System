# 🏦 Credit Wise - Loan Approval Prediction System

## 📋 Overview
**Credit Wise** is a data analytics and machine learning project designed to automate the loan approval process. By analyzing key applicant metrics—such as **Credit Score**, **Income**, **Debt-to-Income (DTI) Ratio**, and **Employment Status**—the system identifies patterns that influence loan eligibility.

This repository contains the Jupyter Notebook for data processing and exploratory data analysis (EDA), along with the dataset and visualization screenshots.

## 📂 Project Structure
* **`credit_wise.ipynb`**: The core Jupyter Notebook containing the data pipeline:
    * Data Loading & Cleaning
    * Exploratory Data Analysis (EDA)
    * Feature Engineering & One-Hot Encoding
* **`loan_approval_data.csv`**: The dataset used for training and analysis.
* **`CreditLoan Images/`**: Folder containing screenshots of the analysis outputs and visualizations.

## 🛠️ Technologies Used
* **Python 3.x**
* **Pandas & NumPy**: For data manipulation and numerical operations.
* **Seaborn & Matplotlib**: For statistical data visualization.
* **Scikit-Learn**: For data preprocessing (Imputation, Label Encoding, One-Hot Encoding).

## 📊 Key Features & Analysis

### 1. Data Cleaning & Preprocessing
* **Missing Value Imputation**: 
    * Numerical columns filled using the **mean** strategy.
    * Categorical columns filled using the **most frequent** strategy.
* **Encoding**:
    * **Label Encoding** applied to `Education_Level` and the target variable `Loan_Approved`.
    * **One-Hot Encoding** applied to nominal categorical features like `Employment_Status`, `Marital_Status`, and `Loan_Purpose`.

### 2. Exploratory Data Analysis (EDA)
The project performs deep-dive visualization to understand the data distribution:

* **Class Balance**: Analyzes the proportion of approved vs. rejected loans to check for dataset imbalance.
* **Income Analysis**: Histograms and box plots for `Applicant_Income` and `Coapplicant_Income` to detect outliers.
* **Credit Score Impact**: Box plots analyzing how Credit Score correlates with Loan Approval status.
* **Correlation Analysis**: A heatmap to visualize the correlation between different numerical features.

### 3. Visualizations
The notebook generates several key insights. Below are descriptions of the visualizations generated (screenshots available in `CreditLoan Images/`):

| Visualization | Description |
| :--- | :--- |
| **Loan Approval Pie Chart** | Visualizes the ratio of Approved vs. Rejected loans. |
| **Income Distribution** | Histograms showing the spread of applicant incomes. |
| **Box Plots (Outliers)** | Detects outliers in Income, Savings, and Credit Score split by Loan Status. |
| **Correlation Heatmap** | Shows relationships between features like Income, Loan Amount, and Credit Score. |

## 🚀 Getting Started

### Prerequisites
Ensure you have Python installed along with the required libraries:
```bash
pip install pandas numpy seaborn matplotlib scikit-learn
