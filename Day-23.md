
# 📊 Day 23 – Customer Segmentation & Elbow Method

> **AI/ML Training Program – Day 23**
>
> Today, I explored Customer Segmentation using K-Means Clustering and learned how clustering results can help businesses understand customer behavior. I also studied Inertia (WCSS) and the Elbow Method to determine a suitable number of clusters for a Machine Learning model.

---

## 🎯 Learning Objectives

- Interpret K-Means customer clusters.
- Understand customer segmentation.
- Analyze cluster centers.
- Understand Inertia and WCSS.
- Learn the Elbow Method.
- Determine a suitable number of clusters.
- Understand the business applications of clustering.

---

## 1. Understanding Customer Segmentation

Customer Segmentation is the process of dividing customers into different groups based on similar characteristics, such as annual income, spending behavior, age, and purchasing patterns.

Using K-Means Clustering, customers can be grouped based on Annual Income and Spending Score.

The model creates clusters that help identify different types of customers.

### Customer Segments

| Segment | Customer Type | Marketing Strategy |
|---|---|---|
| High Income, High Spending | Premium Shoppers | Offer VIP rewards and premium products. |
| High Income, Low Spending | Conservative Spenders | Provide targeted offers and personalized promotions. |
| Average Income, Average Spending | Moderate Spenders | Use regular loyalty programs. |
| Low Income, High Spending | High-Spending Budget Customers | Offer promotions and discounts. |
| Low Income, Low Spending | Budget Shoppers | Promote affordable products. |

### Observation

Customer segmentation helps businesses understand purchasing behavior and develop marketing strategies for different customer groups.

---

## 2. Understanding Cluster Centers

A cluster center, also called a centroid, represents the average position of the data points belonging to a cluster.

In K-Means, centroids are calculated by taking the mean of the data points assigned to each cluster.

### Why Are Centroids Important?

- Represent the center of each cluster.
- Help assign new data points to the nearest cluster.
- Help understand the characteristics of customer groups.
- Support cluster interpretation and analysis.

### Code

```python
centroids = scaler.inverse_transform(
    kmeans.cluster_centers_
)

cluster_centers = pd.DataFrame(
    centroids,
    columns=[
        "Annual Income (k$)",
        "Spending Score (1-100)"
    ]
)

print(cluster_centers)
```

### Interpretation

By analyzing the cluster centers, we can identify whether a group represents high-income customers, low-income customers, high-spending customers, or customers with average spending behavior.

The centroid values help summarize the characteristics of each customer segment.

---

## 3. What Is Inertia?

Inertia is a metric used in K-Means Clustering to measure how close data points are to their assigned cluster centroids.

It calculates the sum of squared distances between each data point and its assigned centroid.

Inertia is also known as **Within-Cluster Sum of Squares (WCSS)**.

### Formula

$$
WCSS = \sum_{i=1}^{K}\sum_{x\in C_i}
\|x-\mu_i\|^2
$$

Where:

- K = Number of clusters.
- Cᵢ = Data points belonging to cluster i.
- x = Individual data point.
- μᵢ = Centroid of cluster i.
- ||x - μᵢ||² = Squared distance between a data point and its centroid.

### What Does Inertia Tell Us?

- Lower inertia means data points are closer to their assigned centroids.
- Higher inertia means data points are farther from their assigned centroids on average.
- Increasing the number of clusters generally decreases inertia.
- Inertia helps evaluate the compactness of clusters.

However, the lowest inertia does not always mean the best clustering because increasing K can keep reducing inertia.

---

## 4. What Is the Elbow Method?

The Elbow Method is a technique used to estimate a suitable number of clusters for K-Means.

It compares the inertia values for different numbers of clusters and helps identify a point where the improvement begins to slow down.

This point is called the elbow.

### How the Elbow Method Works?

1. Select different values of K.
2. Train a K-Means model for each value of K.
3. Calculate inertia for each model.
4. Plot K against inertia.
5. Observe where the decrease in inertia begins to slow down.
6. Select a reasonable K based on the elbow and the usefulness of the clusters.

---

## 5. Applying the Elbow Method

To find a suitable number of clusters, K-Means is trained with K values ranging from 1 to 10.

### Code

```python
inertias = []

k_values = range(1, 11)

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

plt.title("Elbow Method")
plt.xlabel("Number of Clusters (K)")
plt.ylabel("Inertia (WCSS)")
plt.xticks(k_values)

plt.show()
```

### Observation

- Inertia decreases as the number of clusters increases.
- The reduction in inertia is usually larger for smaller K values.
- After the elbow, additional clusters provide smaller improvements.
- K = 5 was selected as a suitable choice for this customer segmentation experiment.

The Elbow Method provides a practical estimate rather than a guaranteed optimal number of clusters.

---

## 6. Why Is the Elbow Method Important?

The Elbow Method helps balance the number of clusters with the compactness of the groups.

### Benefits

- Helps estimate an appropriate number of clusters.
- Avoids selecting an unnecessarily large number of clusters.
- Helps analyze cluster compactness.
- Supports better model selection.
- Makes clustering results easier to interpret.

---

## 7. Business Applications of Customer Segmentation

Customer segmentation can help businesses understand customer preferences and develop targeted strategies.

| Customer Segment | Business Strategy |
|---|---|
| Premium Shoppers | Premium services and loyalty rewards |
| Conservative Spenders | Personalized offers and promotions |
| Moderate Spenders | Regular discounts and loyalty programs |
| High-Spending Budget Customers | Affordable premium products |
| Budget Shoppers | Budget-friendly products and offers |

These are possible strategies based on cluster characteristics, not guaranteed customer behavior.

---

## 📈 Key Learnings

- Customer Segmentation groups customers based on similarities.
- Centroids represent the center of clusters.
- Inertia measures the sum of squared distances from points to their assigned centroids.
- WCSS is another name for inertia in K-Means.
- The Elbow Method helps estimate a suitable number of clusters.
- Increasing K generally decreases inertia.
- Cluster interpretation helps businesses make data-driven decisions.

---

## 💡 Skills Learned

- Customer Segmentation
- Cluster Interpretation
- Centroid Analysis
- Inertia Analysis
- WCSS
- Elbow Method
- K-Means Model Selection
- Business Insight Analysis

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

Day 23 focused on understanding customer segmentation, analyzing cluster centers, and learning Inertia and the Elbow Method. I explored how the number of clusters affects model performance and how clustering results can help businesses understand customer behavior and make better marketing decisions.
```

