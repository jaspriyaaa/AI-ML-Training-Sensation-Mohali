
# 📈 Day 22 – K-Means: Cluster Visualization & Customer Segmentation Analysis

> **AI/ML Training Program – Day 22**
>
> Today, I continued working with K-Means Clustering by exploring cluster visualization, centroid analysis, and customer segmentation insights. Using the Mall Customers dataset, I visualized the five customer groups, explored cluster centers, and learned how clustering results can be interpreted to understand customer behavior.

---

## 🎯 Learning Objectives

- Understand how to visualize K-Means clusters.
- Learn the concept of cluster centroids.
- Visualize customer segmentation.
- Understand the Elbow Method.
- Learn how to select the number of clusters.
- Analyze customer groups based on income and spending behavior.
- Interpret clustering results.

---

## 1. Understanding Cluster Visualization

Cluster visualization helps represent the groups created by a clustering algorithm graphically.

In K-Means, visualization helps identify:

- How data points are grouped.
- Differences between customer segments.
- The location of cluster centroids.
- Patterns in customer income and spending behavior.

For this project, a scatter plot is used to visualize the clusters using:

- Annual Income (k$)
- Spending Score (1-100)

---

## 2. The Elbow Method

The Elbow Method is a technique used to estimate an appropriate number of clusters for K-Means.

It evaluates the Within-Cluster Sum of Squares (WCSS), also known as inertia, for different values of K.

### What is Inertia?

Inertia measures the sum of squared distances between data points and their assigned cluster centroids.

Lower inertia means that data points are closer to their respective centroids.

However, increasing the number of clusters generally decreases inertia, so the lowest inertia alone is not sufficient to select the best K.

### How the Elbow Method Works?

1. Train K-Means for different values of K.
2. Calculate inertia for each value of K.
3. Plot K against inertia.
4. Observe where the decrease in inertia begins to slow down.
5. Select a reasonable K based on the elbow, along with the usefulness of the resulting clusters.

### Code

```python
inertia_values = []

for k in range(1, 11):
    model = KMeans(
        n_clusters=k,
        init="k-means++",
        n_init=10,
        random_state=42
    )

    model.fit(X_scaled)

    inertia_values.append(model.inertia_)
```

### Visualizing the Elbow Method

```python
plt.figure(figsize=(8, 5))

plt.plot(
    range(1, 11),
    inertia_values,
    marker="o"
)

plt.title("Elbow Method for Optimal K")
plt.xlabel("Number of Clusters (K)")
plt.ylabel("Inertia")
plt.xticks(range(1, 11))

plt.show()
```

### Observation

As the number of clusters increases, inertia decreases because data points become closer to their cluster centroids.

The Elbow Method helps identify a point where adding more clusters provides relatively smaller improvements.

For this experiment, K = 5 was used for customer segmentation.

---

## 3. Visualizing K-Means Clusters

The trained K-Means model was used to assign customers to five clusters.

```python
df["Cluster"] = labels

plt.figure(figsize=(10, 6))

sns.scatterplot(
    data=df,
    x="Annual Income (k$)",
    y="Spending Score (1-100)",
    hue="Cluster",
    palette="Set1",
    s=70
)

plt.title("Mall Customer Segmentation (K=5)")
plt.xlabel("Annual Income (k$)")
plt.ylabel("Spending Score (1-100)")

plt.show()
```

### Observation

The scatter plot displays five customer groups based on their annual income and spending score.

Different colors represent different cluster assignments.

This visualization helps identify customer segments with similar spending and income characteristics.

---

## 4. Visualizing Cluster Centroids

Centroids represent the center of each cluster.

The K-Means model calculates centroid positions using the scaled data. To display centroids on the original income and spending scale, inverse transformation is applied using StandardScaler.

### Code

```python
centroids = scaler.inverse_transform(
    kmeans.cluster_centers_
)

plt.figure(figsize=(10, 6))

sns.scatterplot(
    data=df,
    x="Annual Income (k$)",
    y="Spending Score (1-100)",
    hue="Cluster",
    palette="Set1",
    s=70
)

plt.scatter(
    centroids[:, 0],
    centroids[:, 1],
    color="black",
    marker="*",
    s=300,
    label="Centroids"
)

plt.title("Mall Customer Segmentation with Centroids")
plt.xlabel("Annual Income (k$)")
plt.ylabel("Spending Score (1-100)")
plt.legend()

plt.show()
```

### Why Inverse Transformation is Needed?

- K-Means was trained on scaled data.
- The centroids are calculated in the scaled feature space.
- The original dataset uses income and spending score values.
- `inverse_transform()` converts centroid coordinates back to the original scale.

This allows centroids to be displayed correctly on the original scatter plot.

---

## 5. Understanding Cluster Centers

Cluster centers represent the average position of the customers within each cluster.

### Code

```python
cluster_centers = pd.DataFrame(
    centroids,
    columns=["Annual Income (k$)", "Spending Score (1-100)"]
)

print(cluster_centers)
```

### Cluster Centers

| Cluster | Annual Income (k$) | Spending Score |
|---|---:|---:|
| 1 | 55.30 | 49.52 |
| 2 | 86.54 | 82.13 |
| 3 | 25.73 | 79.36 |
| 4 | 88.20 | 17.11 |
| 5 | 26.30 | 20.91 |

*Note: Cluster labels may differ depending on model initialization and data processing. The table represents the cluster centers from this experiment.*

---

## 6. Customer Segment Interpretation

Based on the cluster centers, customers can be broadly categorized into five groups.

### Cluster 1 – Average Income, Average Spending

- Average annual income.
- Average spending score.
- Represents customers with balanced income and spending behavior.

### Cluster 2 – High Income, High Spending

- High annual income.
- High spending score.
- Represents valuable customers who may respond to premium products and loyalty programs.

### Cluster 3 – Low Income, High Spending

- Low annual income.
- High spending score.
- Represents customers who spend actively despite relatively lower income.

### Cluster 4 – High Income, Low Spending

- High annual income.
- Low spending score.
- Represents customers with purchasing potential who may respond to personalized offers.

### Cluster 5 – Low Income, Low Spending

- Low annual income.
- Low spending score.
- Represents customers with relatively lower income and spending activity.

---

## 7. Business Applications of Customer Segmentation

Customer segmentation can help retailers design targeted marketing strategies.

| Customer Segment | Possible Business Strategy |
|---|---|
| High Income, High Spending | Premium offers and loyalty rewards |
| High Income, Low Spending | Personalized promotions |
| Low Income, High Spending | Affordable products and loyalty programs |
| Low Income, Low Spending | Budget-friendly offers |
| Average Income, Average Spending | Regular promotional campaigns |

These strategies are examples of how businesses can use clustering insights for decision-making.

---

## 8. Limitations of K-Means

Although K-Means is useful, it has some limitations.

- The number of clusters K must be selected beforehand.
- It is sensitive to initial centroid positions.
- It can be affected by outliers.
- It works best when clusters are reasonably compact and separated.
- Feature scaling can affect the clustering results.
- Cluster labels do not have predefined meanings.

Understanding these limitations helps in selecting and interpreting clustering models more carefully.

---

## 📈 Key Learnings

- K-Means creates groups based on similarity and distance.
- Cluster visualization helps understand customer segmentation.
- Centroids represent the center of each cluster.
- Inertia measures within-cluster squared distances.
- The Elbow Method helps estimate an appropriate number of clusters.
- Inverse transformation converts scaled centroids back to original feature values.
- Clustering can provide useful insights for business decisions.
- K-Means has limitations that should be considered during analysis.

---

## 💡 Skills Learned

- K-Means Clustering
- Cluster Visualization
- Centroid Analysis
- Elbow Method
- Inertia Analysis
- Customer Segmentation
- Business Insight Interpretation
- Data Visualization
- Unsupervised Learning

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

Day 22 focused on analyzing and interpreting K-Means Clustering results using the Mall Customers dataset. I explored the Elbow Method, visualized customer clusters and centroids, and analyzed customer groups based on annual income and spending score. This session demonstrated how Unsupervised Learning can help businesses discover customer patterns and support data-driven marketing strategies.
```

