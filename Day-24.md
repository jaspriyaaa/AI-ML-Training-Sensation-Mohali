
# 🔬 Day 24 – K-Means: Cluster Experiments & Feature Analysis

> **AI/ML Training Program – Day 24**
>
> Today, I experimented with different values of K and different feature combinations using K-Means Clustering. Using the Mall Customers dataset, I compared inertia values, analyzed customer groups based on Age and Annual Income, and visualized the resulting clusters. This session helped me understand how feature selection and the number of clusters affect clustering results.

---

## 🎯 Learning Objectives

- Experiment with different values of K.
- Compare inertia values.
- Understand how feature selection affects clustering.
- Cluster customers using Age and Annual Income.
- Visualize clusters using scatter plots.
- Compare different clustering configurations.
- Understand practical applications of clustering.

---

## 1. Comparing Different Values of K

The number of clusters K affects how K-Means divides the dataset.

A smaller K creates fewer groups, while a larger K creates more detailed groups.

### Experiment

Train K-Means using the following values:

- K = 3
- K = 4
- K = 5
- K = 6

Compare the inertia values for each model.

### Code

```python
for k in [3, 4, 5, 6]:
    model = KMeans(
        n_clusters=k,
        init="k-means++",
        n_init=10,
        random_state=42
    )

    model.fit(X_scaled)

    print(
        "K =", k,
        "| Inertia =", round(model.inertia_, 2)
    )
```

### Observation

- Inertia generally decreases as K increases.
- Smaller K values create fewer and broader clusters.
- Larger K values create more clusters.
- The Elbow Method helps identify where adding more clusters provides smaller improvements.

---

## 2. Understanding the Effect of K

The number of clusters affects how customer groups are formed.

### K = 3

- Creates three broad customer groups.
- Provides a simpler segmentation.
- May combine customers with different spending behaviors.

### K = 4

- Creates four customer groups.
- Provides more detailed segmentation than K = 3.

### K = 5

- Creates five customer groups.
- Can identify different customer income and spending patterns.

### K = 6

- Creates six customer groups.
- Provides more detailed grouping.
- May divide existing groups into smaller segments.

### Observation

The number of clusters should be selected based on the Elbow Method, cluster quality, and whether the resulting groups are useful for the application.

---

## 3. Cluster Customers Using Age and Annual Income

In the previous experiment, customers were grouped using Annual Income and Spending Score.

In this experiment, the selected features are changed to:

- Age
- Annual Income (k$)

Changing the features changes the characteristics used to calculate distances and assign customers to clusters.

### Code

```python
X_age_income = df[
    ["Age", "Annual Income (k$)"]
]

print(X_age_income.head())
```

### Why Change the Features?

- Age helps understand customer demographics.
- Annual Income helps understand financial characteristics.
- These features can reveal different customer groups.
- Different feature combinations produce different clustering results.

---

## 4. Feature Scaling for Age and Income

Before training K-Means, the selected features are scaled using StandardScaler.

### Code

```python
from sklearn.preprocessing import StandardScaler

scaler2 = StandardScaler()

X_age_income_scaled = scaler2.fit_transform(
    X_age_income
)

print(X_age_income_scaled[:5])
```

### Why Feature Scaling?

K-Means uses Euclidean Distance.

Feature scaling helps prevent numerical differences in feature ranges from disproportionately influencing distance calculations.

StandardScaler transforms features to have approximately a mean of 0 and a standard deviation of 1.

---

## 5. Train K-Means on Age and Annual Income

A K-Means model is trained using five clusters.

### Code

```python
model2 = KMeans(
    n_clusters=5,
    init="k-means++",
    n_init=10,
    random_state=42
)

model2.fit(X_age_income_scaled)

df["AgeIncomeCluster"] = model2.labels_

print(
    df[
        ["Age", "Annual Income (k$)", "AgeIncomeCluster"]
    ].head()
)
```

### Observation

Each customer is assigned to one of the five clusters based on Age and Annual Income.

The cluster labels represent groups formed by the model based on similarities between these features.

---

## 6. Visualizing Age and Income Clusters

A scatter plot is used to visualize the clusters created using Age and Annual Income.

### Code

```python
plt.figure(figsize=(8, 6))

sns.scatterplot(
    data=df,
    x="Age",
    y="Annual Income (k$)",
    hue="AgeIncomeCluster",
    palette="Set1",
    s=70
)

plt.title("Customer Clusters: Age vs Annual Income")
plt.xlabel("Age")
plt.ylabel("Annual Income (k$)")

plt.show()
```

### Observation

- Different colors represent different cluster assignments.
- Customers are grouped based on Age and Annual Income.
- The resulting groups may differ from the previous clustering based on Annual Income and Spending Score.
- Visualization helps identify patterns and similarities among customers.

---

## 7. Comparing Different Feature Combinations

K-Means can produce different clusters depending on the selected features.

### Feature Combination 1

**Annual Income + Spending Score**

This combination helps identify customers based on their financial level and spending behavior.

### Feature Combination 2

**Age + Annual Income**

This combination helps identify customers based on their age and financial characteristics.

### Comparison

| Feature Combination | Purpose |
|---|---|
| Annual Income + Spending Score | Understand spending behavior and income |
| Age + Annual Income | Understand age and financial characteristics |

### Observation

The clusters change when different features are used because the algorithm calculates distances using the selected features.

Feature selection is important because it determines which characteristics the algorithm uses to form groups.

---

## 8. Elbow Curve for K = 2 to 7

The Elbow Method can also be applied to a smaller range of K values.

In this experiment, inertia is calculated for K values from 2 to 7.

### Code

```python
inertias = []

k_values = range(2, 8)

for k in k_values:
    km = KMeans(
        n_clusters=k,
        init="k-means++",
        n_init=10,
        random_state=42
    )

    km.fit(X_scaled)

    inertias.append(km.inertia_)
```

### Visualizing the Elbow Curve

```python
plt.figure(figsize=(8, 5))

plt.plot(
    k_values,
    inertias,
    marker="o"
)

plt.xlabel("Number of Clusters (K)")
plt.ylabel("Inertia (WCSS)")
plt.title("Elbow Curve for K = 2 to 7")
plt.xticks(list(k_values))

plt.show()
```

### Observation

- Inertia generally decreases as K increases.
- The curve helps identify where the reduction in inertia begins to slow down.
- Comparing different values of K helps select a reasonable clustering configuration.
- The Elbow Method is a guide and should be combined with cluster interpretation.

---

## 9. Practical Exercise – Compare Cluster Results

### Task

Compare customer segmentation using the following feature combinations:

1. Annual Income and Spending Score.
2. Age and Annual Income.

### Steps

- Select the required features.
- Apply StandardScaler.
- Train K-Means using K = 5.
- Assign cluster labels.
- Visualize the clusters.
- Compare the resulting groups.

### Expected Learning

Changing the selected features changes the distance calculations and may produce different cluster assignments.

This demonstrates the importance of feature selection in Unsupervised Learning.

---

## 10. Real-World Applications of Clustering

Clustering is used in various fields to identify patterns and group similar data points.

### Applications

- Customer Segmentation in Retail
- Targeted Marketing Campaigns
- Customer Behavior Analysis
- Product Recommendation Systems
- Image Segmentation
- Document Grouping
- Exploratory Analysis of Medical Data
- Fraud and Anomaly Analysis

---

## 📈 Key Learnings

- Different K values produce different clustering results.
- Inertia generally decreases as the number of clusters increases.
- Feature selection affects cluster assignments.
- Age and Annual Income can be used for customer segmentation.
- Feature scaling is important for K-Means.
- Scatter plots help visualize clustering results.
- The Elbow Method helps estimate an appropriate number of clusters.
- Clustering can be applied to different real-world problems.

---

## 💡 Skills Learned

- K-Means Clustering
- Hyperparameter Experimentation
- Feature Selection
- Feature Scaling
- Cluster Visualization
- Inertia Comparison
- Elbow Method
- Customer Segmentation
- Exploratory Data Analysis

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

Day 24 focused on experimenting with K-Means Clustering using different values of K and feature combinations. I compared inertia values, grouped customers using Age and Annual Income, and visualized the resulting clusters. These experiments helped me understand how feature selection and cluster count influence the output of Unsupervised Learning algorithms.
```

