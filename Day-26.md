# 📅 Day 26 of AI/ML Training
## Customer Churn Prediction – Exploratory Data Analysis (EDA) & Customer Behaviour Analysis

### 📌 Introduction

Today, I continued working on the Customer Churn Prediction Machine Learning project by performing Exploratory Data Analysis (EDA).

Exploratory Data Analysis is the process of examining and visualizing data to understand its patterns, relationships, distribution and important characteristics.

In this session, I analysed the relationship between customer churn and different features such as tenure, monthly charges, support tickets and contract type.

The main goal was to understand customer behaviour and identify patterns that may help in predicting customer churn.

### 🎯 Learning Objectives

- Understand Exploratory Data Analysis.
- Analyse the distribution of customer churn.
- Calculate the overall churn percentage.
- Visualize numerical features using box plots.
- Analyse support tickets and contract types.
- Understand the relationship between customer behaviour and churn.
- Identify possible patterns for future Machine Learning models.

### 1. What is Exploratory Data Analysis (EDA)?

Exploratory Data Analysis is the process of studying a dataset using statistics and visualizations before building a Machine Learning model.

EDA helps us understand the data and identify useful patterns, relationships and possible problems.

**Why is EDA important?**

- Helps understand the dataset.
- Identifies patterns and trends.
- Detects unusual values.
- Helps identify relationships between features.
- Supports feature selection.
- Helps prepare data for Machine Learning.

### 2. Importing Required Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_theme(style="whitegrid")
plt.rcParams["figure.figsize"] = (10, 5)
```

These libraries are used for data manipulation, numerical operations and creating visualizations.

### 3. Loading the Dataset

```python
df = pd.read_csv("customer_churn_nlp.csv")

print(df.head())
```

The customer churn dataset is loaded using Pandas.

### 4. Analysing Customer Churn Distribution

```python
churn_counts = df["Churn"].value_counts().sort_index()

print(churn_counts)

sns.countplot(data=df, x="Churn")

plt.title("Customer Retention vs Churn")
plt.xlabel("Churn (0 = Retained, 1 = Churned)")
plt.ylabel("Number of Customers")

plt.show()
```

**Explanation:**

A count plot displays the number of customers in each churn category.

- `0` represents customers who stayed with the company.
- `1` represents customers who left the company.

This visualization helps us understand how many customers are retained and how many have churned.

### 5. Calculating Overall Churn Rate

The churn rate represents the percentage of customers who have left the company.

**Formula:**

Churn Rate = (Number of Churned Customers / Total Customers) × 100

```python
churn_percent = (df["Churn"].sum() / len(df)) * 100

print(f"Overall Churn Rate: {churn_percent:.2f}%")
```

**Output reported in the training material:**

```text
Overall Churn Rate: 31.40%
```

This result is reported in the provided material and has not been independently verified against the CSV dataset.

A churn rate helps businesses understand how many customers are leaving and evaluate their customer retention performance.

### 6. Analysing Tenure vs Churn

Tenure represents the number of months a customer has been associated with the company.

```python
sns.boxplot(data=df, x="Churn", y="Tenure")

plt.title("Tenure by Churn Status")
plt.xlabel("Churn (0 = Retained, 1 = Churned)")
plt.ylabel("Tenure in Months")

plt.show()
```

**Explanation:**

A box plot helps compare the tenure of retained and churned customers.

- Customers with lower tenure may be more likely to leave.
- Customers with longer tenure may have stronger relationships with the company.

The provided training material identifies lower tenure as a feature associated with churn. The actual relationship should be confirmed by examining the dataset and visualization.

### 7. Analysing Monthly Charges vs Churn

MonthlyCharges represents the amount paid by a customer each month.

```python
sns.boxplot(data=df, x="Churn", y="MonthlyCharges")

plt.title("Monthly Charges by Churn Status")
plt.xlabel("Churn (0 = Retained, 1 = Churned)")
plt.ylabel("Monthly Charges")

plt.show()
```

**Explanation:**

This box plot compares the monthly charges of retained and churned customers.

It helps us investigate whether customers paying higher monthly charges are more likely to leave.

Higher monthly charges may be associated with dissatisfaction, but this relationship should be verified using the actual data.

### 8. Analysing Support Tickets vs Churn

SupportTickets represents the number of customer support requests or complaints made by a customer.

```python
sns.countplot(data=df, x="SupportTickets", hue="Churn")

plt.title("Support Tickets by Churn Status")
plt.xlabel("Number of Support Tickets")
plt.ylabel("Number of Customers")

plt.show()
```

**Explanation:**

This chart compares the number of support tickets for retained and churned customers.

- Support tickets may indicate customer problems.
- Frequent complaints may be associated with dissatisfaction.
- Analysing support requests can help businesses understand customer issues.

However, the relationship between support tickets and churn must be confirmed through the data rather than assumed.

### 9. Analysing Contract Type vs Churn

Contract represents the type of agreement selected by the customer.

```python
sns.countplot(data=df, x="Contract", hue="Churn")

plt.title("Churn Across Contract Types")
plt.xlabel("Contract Type")
plt.ylabel("Number of Customers")

plt.show()
```

**Explanation:**

This chart compares retained and churned customers across different contract categories.

Common contract types may include:

- Month-to-month.
- One-year contract.
- Two-year contract.

The visualization helps us investigate whether customers with different contract types have different churn patterns.

For example, customers with long-term contracts may behave differently from customers with monthly contracts, but this should be verified using the actual dataset.

### 10. Understanding Customer Behaviour Through EDA

By analysing different customer features, we can investigate possible reasons behind customer churn.

| Feature | What We Can Investigate |
|---|---|
| Tenure | Whether newer customers are more likely to leave |
| MonthlyCharges | Whether higher charges are associated with churn |
| SupportTickets | Whether frequent support requests relate to churn |
| Contract | Whether contract type influences retention patterns |
| CustomerFeedback | Whether customer opinions reveal dissatisfaction |

CustomerFeedback contains written text. It may be useful in a later stage of the project for Natural Language Processing (NLP), such as analysing sentiment or identifying common customer complaints.

### 11. Practical Exercises

**Exercise 1: Display the First 10 Rows**

```python
print(df.head(10))
```

**Exercise 2: Find the Number of Rows and Columns**

```python
print(df.shape)
```

**Exercise 3: Count Retained and Churned Customers**

```python
print(df["Churn"].value_counts())
```

**Exercise 4: Calculate the Number of Churned Customers**

```python
churned = df[df["Churn"] == 1]

print("Churned Customers:", len(churned))
```

**Exercise 5: Display Customers with More Than 3 Support Tickets**

```python
result = df[df["SupportTickets"] > 3]

print(result)
```

**Exercise 6: Calculate the Churn Rate**

```python
churn_rate = (df["Churn"].sum() / len(df)) * 100

print(f"Churn Rate: {churn_rate:.2f}%")
```

**Exercise 7: Compare Tenure of Churned and Retained Customers**

```python
print(df.groupby("Churn")["Tenure"].mean())
```

This code calculates the average tenure for both churn categories.

**Exercise 8: Compare Monthly Charges**

```python
print(df.groupby("Churn")["MonthlyCharges"].mean())
```

This code calculates the average monthly charges of retained and churned customers.

### 12. Applications of Exploratory Data Analysis

EDA is useful in:

1. **Customer Churn Prediction:** Identifying patterns that may help predict customers who could leave.
2. **Fraud Detection:** Identifying unusual transactions and suspicious activities.
3. **Sales Analysis:** Understanding sales trends and customer purchasing behaviour.
4. **Customer Behaviour Analysis:** Studying customer preferences and interactions.
5. **Healthcare Analysis:** Exploring patient data and identifying patterns.
6. **Business Decision-Making:** Supporting decisions using data-based insights.

### 💡 Key Learnings

- Learned the concept of Exploratory Data Analysis.
- Analysed customer churn distribution.
- Calculated the overall churn percentage.
- Used count plots to visualize categorical data.
- Used box plots to compare numerical features.
- Analysed tenure, monthly charges and support tickets.
- Investigated the relationship between contract types and churn.
- Understood how customer data can support business decisions.

### 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

### 📌 Conclusion

Day 26 focused on Exploratory Data Analysis for the Customer Churn Prediction project. I explored the churn distribution and analysed customer features such as tenure, monthly charges, support tickets and contract types using visualizations.

EDA helps identify possible patterns in customer behaviour and provides a foundation for data preprocessing, feature engineering and Machine Learning model development.

---
**Day 26 Completed – Customer Churn Prediction: Exploratory Data Analysis & Customer Behaviour Analysis** 🚀
