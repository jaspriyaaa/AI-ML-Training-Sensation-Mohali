
# 📊 Day 20 – Introduction to Clustering & Exploratory Data Analysis

> **AI/ML Training Program – Day 20**
>
> Today, I explored the fundamentals of Unsupervised Learning and Clustering. Using the Mall Customers dataset, I learned how Machine Learning algorithms discover hidden patterns in data without predefined labels. I also performed Exploratory Data Analysis (EDA) to understand customer behavior based on annual income and spending score.

---

## 🎯 Learning Objectives

- Understand Supervised and Unsupervised Learning.
- Learn the concept of Clustering.
- Understand the purpose of customer segmentation.
- Explore the Mall Customers dataset.
- Perform Exploratory Data Analysis (EDA).
- Analyze dataset structure and statistical information.
- Visualize customer data using scatter plots.

---

## 1. Supervised vs Unsupervised Learning

Machine Learning can be divided into different approaches based on how algorithms learn from data.

| Supervised Learning | Unsupervised Learning |
|---|---|
| Uses labelled data | Uses unlabelled data |
| Learns from input-output pairs | Discovers hidden patterns |
| Predicts known target values | Finds groups or relationships |
| Examples: Classification, Regression | Examples: Clustering, Association |

### What is Unsupervised Learning?

Unsupervised Learning is a Machine Learning approach in which an algorithm learns from data without predefined target labels. It discovers patterns, similarities, and relationships within the dataset.

### Example

Imagine a collection of coins. Without knowing their country or value, we can group them according to their size, color, or weight.

Similarly, Unsupervised Learning groups similar data points together based on their characteristics.

---

## 2. Introduction to Clustering

Clustering is an Unsupervised Learning technique used to group similar data points into clusters.

Data points within the same cluster are more similar to each other, while data points belonging to different clusters may have different characteristics.

### Applications of Clustering

- Customer Segmentation
- Market Analysis
- Recommendation Systems
- Image Segmentation
- Document Grouping
- Anomaly Detection

### What is Customer Segmentation?

Customer Segmentation is the process of dividing customers into groups based on similar characteristics, such as income, spending habits, age, and purchasing behavior.

Businesses use customer segmentation to understand their customers and develop better marketing strategies.

---

## 3. Project Introduction – Mall Customers Dataset

**Project:** Customer Segmentation for Retail

**Dataset:** Mall Customers Dataset

The dataset contains customer information collected from a shopping mall. It helps identify different customer groups based on their income and spending behavior.

### Dataset Features

| Feature | Description |
|---|---|
| CustomerID | Unique identification number of each customer |
| Gender | Gender of the customer |
| Age | Age of the customer |
| Annual Income (k$) | Annual income of the customer in thousands of dollars |
| Spending Score (1-100) | Score assigned based on customer spending behavior |

### Dataset Information

- Total records: 200 customers
- Total columns: 5
- Missing values: 0

---

## 4. Import Required Libraries

The following libraries are used for data manipulation, visualization, and Machine Learning.

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler

import warnings
warnings.filterwarnings("ignore")
```

### Libraries Used

- **NumPy:** Numerical operations.
- **Pandas:** Data manipulation and analysis.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.
- **Scikit-learn:** Machine Learning algorithms and preprocessing.

---

## 5. Load the Dataset

Loaded the Mall Customers dataset using Pandas.

```python
df = pd.read_csv("Mall_Customers.csv")

print("Dataset Shape:", df.shape)

print(df.head())
```

### Expected Output

```text
(200, 5)
```

The dataset contains 200 rows and 5 columns.

---

## 6. Exploratory Data Analysis (EDA)

Exploratory Data Analysis helps understand the structure, distribution, and characteristics of data before applying a Machine Learning algorithm.

### Dataset Information

```python
df.info()
```

This provides information about:

- Column names
- Data types
- Number of non-null values
- Memory usage

### Statistical Summary

```python
print(df.describe())
```

The `describe()` function provides statistical information such as:

- Mean
- Standard deviation
- Minimum value
- Maximum value
- Quartiles

### Checking Missing Values

```python
print(df.isnull().sum())
```

This helps identify missing values in each column.

### Dataset Summary

| Feature | Mean |
|---|---:|
| Age | 38.85 |
| Annual Income | 60.56 |
| Spending Score | 50.20 |

- Total customers: 200
- Total columns: 5
- Missing values: 0

---

## 7. Visualizing the Raw Data

A scatter plot was created to understand the relationship between Annual Income and Spending Score.

```python
plt.figure(figsize=(8, 5))

sns.scatterplot(
    data=df,
    x="Annual Income (k$)",
    y="Spending Score (1-100)"
)

plt.title("Annual Income vs Spending Score")
plt.xlabel("Annual Income (k$)")
plt.ylabel("Spending Score (1-100)")

plt.show()
```

### Observations

The scatter plot provides an initial understanding of customer behavior.

- Customers have different income levels.
- Spending scores vary among customers.
- Some customers have high income and high spending scores.
- Some customers have high income but low spending scores.
- Customers with similar income and spending patterns may form groups.

These patterns suggest that clustering can be used to identify customer segments.

---

## 8. Why Customer Segmentation is Important?

Customer segmentation helps businesses understand different types of customers and their purchasing behavior.

### Benefits

- Helps identify high-value customers.
- Supports personalized marketing campaigns.
- Improves customer engagement.
- Helps businesses understand spending patterns.
- Supports better business decision-making.

---

## 📈 Key Learnings

- Unsupervised Learning works with unlabelled data.
- Clustering groups similar data points.
- Customer segmentation helps identify customer behavior patterns.
- EDA helps understand the dataset before model training.
- Scatter plots help visualize relationships between features.
- The Mall Customers dataset can be used to explore customer segmentation.

---

## 💡 Skills Learned

- Unsupervised Learning
- Clustering Fundamentals
- Customer Segmentation
- Exploratory Data Analysis
- Data Visualization
- Dataset Analysis
- Pandas
- Seaborn

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## ✅ Conclusion

Day 20 introduced the fundamentals of Unsupervised Learning and Clustering using the Mall Customers dataset. I explored customer data, performed Exploratory Data Analysis, and visualized the relationship between Annual Income and Spending Score. This session provided a foundation for understanding how clustering algorithms can identify meaningful groups in data.
```

