# 📅 Day 25 of AI/ML Training
## Customer Churn Prediction – Introduction, Dataset Loading & Data Inspection

### 📌 Introduction

Today, I started working on a new Machine Learning project called **Customer Churn Prediction**. Customer churn refers to the situation in which a customer stops using a company's products or services.

Businesses analyse customer data to understand customer behaviour, identify possible reasons for customer loss, and improve customer retention. Machine Learning can help companies predict which customers are more likely to leave.

In this session, I explored the Customer Churn dataset using Python and performed basic data inspection to understand its structure, features and data quality.

### 🎯 Learning Objectives

- Understand the concept of Customer Churn Prediction.
- Learn why churn prediction is important for businesses.
- Load a CSV dataset using Pandas.
- Inspect dataset structure, rows and columns.
- Understand numerical, categorical and target features.
- Check missing values and duplicate records.
- Perform basic statistical analysis.

### 1. Understanding Customer Churn

Customer churn occurs when a customer stops purchasing from or using the services of a company.

For example, if a customer cancels their subscription to a telecom company, that customer is considered churned.

**Why is Customer Churn Prediction important?**

- Helps businesses identify customers who may leave.
- Improves customer satisfaction.
- Helps companies develop retention strategies.
- Reduces the cost of acquiring new customers.
- Supports better business decision-making.

### 2. Understanding the Dataset

The project uses a dataset named `customer_churn_nlp.csv`.

The dataset contains **500 rows and 7 columns**, as reported in the training material.

| Feature | Description |
|---|---|
| Tenure | Number of months a customer has stayed with the company |
| MonthlyCharges | Monthly amount charged to the customer |
| SupportTickets | Number of customer support requests or complaints |
| Contract | Type of contract selected by the customer |
| CustomerFeedback | Written feedback provided by the customer |
| Churn | Target variable indicating whether the customer left or stayed |

The complete list of columns should be verified using `df.columns`, because the provided description does not explicitly identify all seven columns.

### 3. Importing Required Libraries

```python
import pandas as pd
import numpy as np
import
