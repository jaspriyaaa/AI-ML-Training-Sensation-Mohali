
# 🌳 Day 21 – K-Means Clustering & Feature Scaling

> **AI/ML Training Program – Day 21**
>
> Today, I learned about the K-Means Clustering algorithm, one of the most commonly used Unsupervised Learning algorithms. I explored how K-Means groups similar data points using centroids, why feature scaling is important, and how to implement K-Means on the Mall Customers dataset.

---

## 🎯 Learning Objectives

- Understand the K-Means Clustering algorithm.
- Learn the concept of centroids.
- Understand Euclidean Distance.
- Learn the working steps of K-Means.
- Understand the importance of Feature Scaling.
- Implement StandardScaler.
- Train a K-Means model.
- Assign cluster labels to customers.

---

## 1. Introduction to K-Means Clustering

K-Means is an Unsupervised Learning algorithm used to divide data into K different clusters.

It groups data points based on similarity and distance from cluster centers called centroids.

### What is K in K-Means?

K represents the number of clusters we want to create.

For example:

- K = 2 creates two clusters.
- K = 3 creates three clusters.
- K = 5 creates five clusters.

The algorithm assigns each data point to the cluster whose centroid is closest to it.

---

## 2. Understanding Centroids

A centroid is the center point of a cluster.

In K-Means, the centroid represents the average position of all data points belonging to a particular cluster.

### How Centroids Work?

1. Initial centroids are selected.
2. Data points are assigned to the nearest centroid.
3. The centroid is recalculated using the assigned data points.
4. The process continues until the centroids stop changing significantly or the algorithm reaches its stopping condition.

---

## 3. Understanding Euclidean Distance

K-Means uses Euclidean Distance to calculate the distance between data points and cluster centroids.

### Formula

\[
d=\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}
\]

Where:

- \(x_1, y_1\) represent the coordinates of the first point.
- \(x_2, y_2\) represent the coordinates of the second point.
- \(d\) represents the distance between the two points.

### Example

Suppose two points are:

- Point A = (2, 3)
- Point B = (5, 7)

The distance is:

\[
d=\sqrt{(5-2)^2+(7-3)^2}
\]

\[
d=\sqrt{9+16}
\]

\[
d=\sqrt{25}=5
\]

The distance between the two points is 5.

---

## 4. How K-Means Works

K-Means follows an iterative process to create clusters.

### Step 1: Choose K

Select the number of clusters to create.

### Step 2: Initialize Centroids

Select initial cluster centers.

### Step 3: Assign Data Points

Assign each data point to the nearest centroid using distance calculations.

### Step 4: Update Centroids

Calculate new centroids using the mean of the assigned data points.

### Step 5: Repeat

Repeat the assignment and centroid update steps until the centroids stop changing significantly or the algorithm reaches its stopping condition.

### Working Flow

```text
Choose K
   ↓
Initialize Centroids
   ↓
Assign Points to Nearest Centroid
   ↓
Calculate New Centroids
   ↓
Repeat the Process
   ↓
Final Clusters
```

---

## 5. Selecting Features for Clustering

For customer segmentation, the following two features were selected:

- Annual Income (k$)
- Spending Score (1-100)

These features help identify customers based on their financial characteristics and spending behavior.

```python
X = df[
    ["Annual Income (k$)", "Spending Score (1-100)"]
]

print(X.head())
```

### Why These Features?

- Annual Income helps understand the customer's financial level.
- Spending Score helps understand the customer's spending behavior.
- Together, these features help identify meaningful customer groups.

---

## 6. Understanding Feature Scaling

Feature Scaling is a preprocessing technique used to bring numerical features to a comparable scale.

K-Means uses distance calculations, so features with larger numerical ranges can influence the clustering process more strongly.

### Example

Suppose a dataset contains:

- Age ranging from 18 to 70.
- Annual Income ranging from 15 to 150.
- Spending Score ranging from 1 to 100.

Features with larger numerical ranges may contribute more to distance calculations.

Feature scaling helps make the distance calculation more balanced.

---

## 7. StandardScaler

StandardScaler transforms numerical features so that they have approximately:

- Mean = 0
- Standard Deviation = 1

### Formula

\[
z=\frac{x-\mu}{\sigma}
\]

Where:

- \(x\) = Original value
- \(\mu\) = Mean of the feature
- \(\sigma\) = Standard deviation
- \(z\) = Scaled value

### Implementation

```python
from sklearn.preprocessing import StandardScaler

X = df[
    ["Annual Income (k$)", "Spending Score (1-100)"]
]

scaler = StandardScaler()

X_scaled = scaler.fit_transform(X)

print(X_scaled[:5])
```

### Benefits of Feature Scaling

- Prevents features with larger ranges from dominating distance calculations.
- Makes features more comparable.
- Helps create more meaningful clusters.
- Improves the effectiveness of distance-based algorithms.

---

## 8. Training the K-Means Model

After scaling the features, the K-Means model was trained with K = 5.

### Model Configuration

- **n_clusters = 5**
  - Creates five customer clusters.

- **init = "k-means++"**
  - Uses an initialization method that helps select better starting centroids.

- **n_init = 10**
  - Runs the algorithm with different centroid initializations and selects the best result based on inertia.

- **random_state = 42**
  - Ensures reproducible results.

### Code

```python
from sklearn.cluster import KMeans

kmeans = KMeans(
    n_clusters=5,
    init="k-means++",
    n_init=10,
    random_state=42
)

kmeans.fit(X_scaled)

labels = kmeans.labels_

print("Model training completed!")
print("First 10 cluster labels:", labels[:10])
```

### Expected Output

```text
Model training completed!
First 10 cluster labels: [4 2 4 2 4 2 4 2 4 2]
```

*Note: Cluster labels are identifiers. Their numerical order has no special meaning.*

---

## 9. Assigning Cluster Labels

After training, each customer is assigned to a cluster based on the nearest centroid.

```python
df["Cluster"] = labels

print(df.head())
```

The new `Cluster` column represents the cluster assigned to each customer.

### Example

| CustomerID | Annual Income | Spending Score | Cluster |
|---|---:|---:|---:|
| 1 | 15 | 39 | 4 |
| 2 | 15 | 81 | 2 |
| 3 | 16 | 6 | 4 |
| 4 | 16 | 77 | 2 |
| 5 | 17 | 40 | 4 |

*Note: The cluster values shown are illustrative examples.*

---

## 📈 Key Learnings

- K-Means is an Unsupervised Learning algorithm.
- K represents the number of clusters.
- Centroids represent the center of clusters.
- Euclidean Distance helps assign data points to clusters.
- K-Means repeatedly updates centroids.
- Feature scaling is important for distance-based algorithms.
- StandardScaler transforms features into comparable scales.
- Cluster labels represent the groups assigned by the algorithm.

---

## 💡 Skills Learned

- K-Means Clustering
- Unsupervised Learning
- Euclidean Distance
- Centroid Understanding
- Feature Scaling
- StandardScaler
- Model Training
- Cluster Assignment

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

---

## ✅ Conclusion

Day 21 focused on understanding and implementing K-Means Clustering. I learned how centroids, Euclidean Distance, and iterative cluster assignments work together to group similar data points. I also explored Feature Scaling using StandardScaler and trained a K-Means model to assign customer clusters based on Annual Income and Spending Score.
```

