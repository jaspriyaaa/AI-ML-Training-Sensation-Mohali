
# ⚙️ Day 16: Decision Trees – Overfitting, Regularization & Hyperparameter Tuning

> **AI/ML Training Program – Day 16**
>
> Today, I continued learning about Decision Trees by exploring overfitting, regularization, and hyperparameter tuning. Using the Titanic Survival Prediction dataset, I compared training and testing performance, explored techniques to control tree complexity, and evaluated different tree depths to improve model generalization.

---

## 📌 Learning Objectives

- Understand overfitting in Decision Trees.
- Compare training and testing accuracy.
- Learn Decision Tree regularization techniques.
- Understand Decision Tree hyperparameters.
- Perform hyperparameter tuning.
- Understand the bias-variance trade-off.
- Evaluate model performance.

---

## 📂 Dataset

**Dataset Used:** Titanic Survival Prediction Dataset

**Target Variable:**
- Survived

**Features Used:**
- Pclass
- Age
- Fare
- SibSp
- Parch
- IsFemale

---

## 🌲 Section 1: Understanding Overfitting

Analyzed how an unconstrained Decision Tree can overfit the training data.

### What is Overfitting?

Overfitting occurs when a model learns the training data too closely, including noise and unnecessary patterns, resulting in poor performance on unseen data.

### Observation

- Training accuracy became very high.
- The tree became deeper and more complex.
- Testing accuracy did not improve proportionally.
- The model struggled to generalize to unseen data.

This demonstrates the problem of overfitting.

---

## ⚙️ Section 2: Regularization in Decision Trees

Regularization helps control the complexity of a Decision Tree to reduce overfitting and improve generalization.

### Hyperparameters

### 1️⃣ max_depth

- Limits the maximum depth of the tree.
- Smaller depth produces a simpler tree.
- Helps prevent excessive splitting.

### 2️⃣ min_samples_split

- Specifies the minimum number of samples required to split an internal node.
- Higher values reduce unnecessary splits.

### 3️⃣ min_samples_leaf

- Specifies the minimum number of samples required in a leaf node.
- Prevents the creation of very small leaf nodes.
- Helps improve model generalization.

---

## 📊 Section 3: Hyperparameter Tuning

Experimented with different Decision Tree depths ranging from 1 to 15.

### Process

- Trained a Decision Tree for each depth.
- Calculated training accuracy.
- Calculated testing accuracy.
- Compared the performance of different tree depths.
- Examined how tree depth affects model complexity and accuracy.

---

## 📈 Section 4: Training vs Testing Accuracy

Created a graph comparing training and testing accuracy for different tree depths.

### Observations

- Shallow trees may underfit the data.
- Increasing depth can improve performance initially.
- Deep trees may memorize the training data.
- Testing accuracy may decrease as overfitting increases.

### Bias-Variance Trade-off

| Model Complexity | Behavior |
|---|---|
| Low Complexity | High bias and possible underfitting |
| Balanced Complexity | Better generalization |
| High Complexity | High variance and possible overfitting |

---

## 📋 Section 5: Model Evaluation

Evaluated the Decision Tree classifier using performance metrics.

### Evaluation Metrics

- Accuracy Score
- Classification Report
- Confusion Matrix

These metrics help understand how well the model predicts survival and how many predictions are correct or incorrect.

---

## 📈 Key Learnings

- Deep Decision Trees can overfit training data.
- Regularization helps control model complexity.
- `max_depth` limits tree depth.
- `min_samples_split` controls node splitting.
- `min_samples_leaf` controls leaf size.
- Hyperparameter tuning helps identify a suitable model configuration.
- The bias-variance trade-off helps explain model performance.
- Training and testing accuracy should be compared to assess generalization.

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

## 🎯 Skills Gained

- Overfitting Analysis
- Decision Tree Regularization
- Hyperparameter Tuning
- Bias-Variance Trade-off
- Model Evaluation
- Accuracy Comparison
- Model Generalization

---

## ✅ Conclusion

Day 16 focused on improving Decision Tree performance by understanding overfitting, regularization, and hyperparameter tuning. I experimented with different tree depths, compared training and testing accuracy, and explored model evaluation techniques. These concepts provide a foundation for advanced ensemble learning algorithms such as Random Forests.
