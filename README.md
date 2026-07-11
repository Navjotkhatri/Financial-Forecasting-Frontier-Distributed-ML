# Big Data Analytics with Apache Spark

## 📌 Project Overview

This project demonstrates the use of **Apache Spark** for large-scale data processing, exploratory data analysis (EDA), machine learning, real-time streaming, and data parallelism using the **Bank Marketing Dataset**.

The objective is to analyze customer data, build predictive machine learning models, process streaming data in real time, and leverage Spark's distributed computing capabilities.

---

## 📂 Dataset

**Dataset:** Bank Marketing Dataset (`bank.csv` / `bank_clean.csv`)

The dataset contains customer information such as:

- Age
- Job
- Marital Status
- Education
- Balance
- Housing Loan
- Personal Loan
- Contact Type
- Campaign Information
- Previous Marketing Outcome
- Target Variable (`y`) – Whether the client subscribed to a term deposit.

---

# Technologies Used

- Apache Spark 3.5
- PySpark
- Spark SQL
- Spark MLlib
- Spark Structured Streaming
- Python
- Google Colab
- Ubuntu (WSL)
- Jupyter Notebook

---

# Project Structure

```
BigData-Spark/
│
├── EDA/
├── Spark_SQL/
├── Spark_ML/
├── Spark_Streaming/
├── Data_Parallelism/
├── bank.csv
├── bank_clean.csv
├── README.md
```

---

# Project Modules

## 1. Exploratory Data Analysis (EDA)

Performed data exploration using Spark DataFrames.

### Tasks

- Display schema
- Summary statistics
- Missing value handling
- Outlier detection
- Filtering and sorting
- GroupBy operations
- Correlation analysis
- Feature engineering
- Data visualization

---

## 2. Spark SQL

Implemented SQL queries using temporary views.

### Examples

- Average balance by age group
- Most common job categories
- Subscription rate by education
- Contact method analysis
- Loan default analysis

---

## 3. Machine Learning using Spark ML

Built classification models to predict whether a client will subscribe to a term deposit.

### Models Used

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

### Workflow

- Data preprocessing
- Feature engineering
- StringIndexer
- VectorAssembler
- Train/Test Split
- Model Training
- Model Evaluation
- Hyperparameter Tuning
- Feature Importance Analysis

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Area Under ROC (AUC)

---

## 4. Spark Structured Streaming

Implemented real-time analytics using Spark Structured Streaming.

### Tasks

- Simulated streaming from bank dataset
- Real-time aggregation
- Window operations
- Watermarking
- Late data handling
- Real-time prediction using trained ML model

---

## 5. Data Parallelism

Demonstrated Spark's distributed processing capabilities.

### Implemented

- Dataset partitioning
- Parallel aggregations
- Parallel machine learning
- Resource monitoring
- Task scheduling
- Performance analysis

---

# Key Features

- Distributed Data Processing
- Spark SQL Analytics
- Machine Learning Pipeline
- Real-Time Streaming Analytics
- Window Operations
- Watermarking
- Data Parallelism
- Resource Monitoring
- Model Evaluation
- Hyperparameter Tuning

---

# Results

The trained models achieved the following performance:

| Model | Accuracy | Precision | Recall | F1 Score | AUC |
|---------|----------|-----------|--------|----------|------|
| Logistic Regression | 90.83% | 89.29% | 90.83% | 89.26% | 0.898 |
| Decision Tree | 90.83% | 89.38% | 90.83% | 89.56% | 0.234 |
| Random Forest | 89.58% | 88.10% | 89.58% | 85.17% | 0.893 |

---

# Learning Outcomes

Through this project, the following Apache Spark concepts were explored:

- Spark DataFrames
- Spark SQL
- Distributed Data Processing
- Spark MLlib
- Structured Streaming
- Window Operations
- Watermarking
- Feature Engineering
- Parallel Computing
- Model Evaluation
- Resource Management
- Task Scheduling

---

Big Data Analytics | Apache Spark | Machine Learning | Data Engineering

---

## ⭐ If you found this project useful, don't forget to star the repository!
