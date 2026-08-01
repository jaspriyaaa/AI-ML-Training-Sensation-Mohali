# 📅 Day 29 of AI/ML Training
## Customer Churn Prediction – Model Training & Performance Evaluation

### 📌 Introduction

Today, I continued working on the Customer Churn Prediction project by training and evaluating Machine Learning classification models.

After performing data inspection, Exploratory Data Analysis (EDA), NLP and Feature Engineering, the next step was to train Machine Learning algorithms using the prepared feature matrix `X` and target variable `y`.

In this session, I trained two classification algorithms: **Logistic Regression** and **Random Forest Classifier**. I also evaluated their performance using accuracy, confusion matrices and classification reports.

This session helped me understand how Machine Learning models learn from customer data and how their prediction performance can be measured.

### 🎯 Learning Objectives

- Understand the concept of Machine Learning model training.
- Understand training and testing datasets.
- Learn the purpose of train-test splitting.
- Train a Logistic Regression classifier.
- Train a Random Forest classifier.
- Generate predictions using trained models.
- Calculate model accuracy.
- Understand confusion matrices.
- Learn precision, recall, F1-score and support.
- Compare the performance of different classification algorithms.

### 1. What Is Model Training?

Model training is the process in which a Machine Learning algorithm learns patterns and relationships from data.

During training, the algorithm uses input features and their corresponding target labels to learn how to make predictions.

In the Customer Churn Prediction project, the model learns from features such as:

- Tenure
- MonthlyCharges
- SupportTickets
- Contract
- CustomerFeedback-derived features

The target variable is `Churn`.

- `0` = Customer retained.
- `1` = Customer churned.

After training, the model can use new customer information to predict whether a customer is likely to leave or stay.

### 2. Understanding Training Data and Testing Data

Before training a Machine Learning model, the dataset is divided into two parts.

| Dataset | Purpose |
|---|---|
| Training Dataset | Used by the model to learn patterns |
| Testing Dataset | Used to evaluate the model on unseen data |

**Training Data:** The model learns relationships between the input features and target values using training data.

**Testing Data:** The test dataset is not used during training. It is used to check how well the trained model performs on data it has not seen before.

This helps evaluate the model's ability to generalize to new customers.

### 3. What Is Train-Test Splitting?

Train-test splitting is the process of dividing a dataset into training and testing subsets.

In this project, I used an 80:20 split.

- 80% of the data is used for training.
- 20% of the data is used for testing.

For a dataset containing 500 records, this corresponds to 400 training records and 100 testing records.

### 4. Splitting the Dataset

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.20,
    random_state=42,
    stratify=y
)

print("Training set size:", X_train.shape[0])
print("Testing set size:", X_test.shape[0])
```

**Explanation of Parameters:**

- `X`: Input feature matrix.
- `y`: Target variable.
- `test_size=0.20`: Uses 20% of the dataset for testing.
- `random_state=42`: Ensures the split can be reproduced.
- `stratify=y`: Maintains approximately the same class proportions in the training and testing sets.

**Output reported in the training material:**

```text
Training set size: 400
Testing set size: 100
```

This means that 400 customer records are used for training and 100 customer records are used for testing.

### 5. Understanding Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm used for classification problems.

Although its name contains the word regression, it is commonly used to predict categorical outcomes.

In this project, Logistic Regression predicts whether a customer will stay with the company or leave.

It calculates a probability for a class using the logistic function and uses a decision threshold, commonly 0.5, to assign a class label.

**Example:**

- Probability of churn = 0.85 → Predicted churn.
- Probability of churn = 0.20 → Predicted retention.

The default classification threshold is generally 0.5.

### 6. Training the Logistic Regression Model

```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

model_lr = LogisticRegression(
    max_iter=1000,
    random_state=42
)

model_lr.fit(X_train, y_train)

y_pred_lr = model_lr.predict(X_test)

acc_lr = accuracy_score(y_test, y_pred_lr)

print("Logistic Regression Accuracy:",
      f"{acc_lr * 100:.2f}%")
```

**Explanation:**

- `LogisticRegression()` creates the classification model.
- `max_iter=1000` allows the optimization process up to 1000 iterations.
- `fit()` trains the model using the training data.
- `predict()` generates predictions for the test dataset.
- `accuracy_score()` calculates the proportion of correct predictions.

### 7. Understanding Random Forest Classifier

Random Forest is a Machine Learning algorithm that combines multiple Decision Trees to make predictions.

Instead of depending on a single decision tree, Random Forest builds several trees and combines their predictions.

For classification, the trees generally contribute to a majority-vote prediction.

**How Random Forest works:**

1. Creates multiple decision trees.
2. Uses different samples of the training data to build trees.
3. Selects subsets of features during tree construction.
4. Each tree makes a prediction.
5. Combines predictions using majority voting.

Random Forest can capture more complex patterns and relationships in data compared with a simple model in many situations.

### 8. Training the Random Forest Model

```python
from sklearn.ensemble import RandomForestClassifier

model_rf = RandomForestClassifier(
    n_estimators=100,
    random_state=42
)

model_rf.fit(X_train, y_train)

y_pred_rf = model_rf.predict(X_test)

acc_rf = accuracy_score(y_test, y_pred_rf)

print("Random Forest Accuracy:",
      f"{acc_rf * 100:.2f}%")
```

**Explanation:**

- `RandomForestClassifier()` creates the Random Forest classification model.
- `n_estimators=100` creates 100 decision trees.
- `random_state=42` helps make the experiment reproducible.
- `fit()` trains the model.
- `predict()` generates predictions for the test dataset.
- `accuracy_score()` calculates the model's accuracy.

### 9. Comparing Logistic Regression and Random Forest

```python
print("Logistic Regression:",
      f"{acc_lr * 100:.2f}%")

print("Random Forest:",
      f"{acc_rf * 100:.2f}%")
```

The provided PDF reports the following results:

```text
Logistic Regression Accuracy: 100.00%
Random Forest Accuracy: 100.00%
```

These results have not been independently verified against the dataset.

A 100% accuracy score is unusually high for a real-world customer churn problem and should be investigated carefully.

Possible reasons include:

- Data leakage.
- A simple or synthetic dataset.
- Features that indirectly reveal the target.
- A small or unrepresentative test dataset.
- An unusually easy classification problem.

A high accuracy score alone does not guarantee that a model will perform well on real-world customers.

### 10. What Is Accuracy?

Accuracy measures the percentage of predictions that are correctly classified.

**Formula:**

Accuracy = Correct Predictions / Total Predictions

\[
\text{Accuracy}=\frac{TP+TN}{TP+TN+FP+FN}
\]

Where:

- TP = True Positive.
- TN = True Negative.
- FP = False Positive.
- FN = False Negative.

**Example:**

If a model correctly predicts 90 out of 100 customers, then:

Accuracy = 90 / 100 = 90%

Accuracy is useful for understanding overall model performance, but it may not be sufficient when the dataset contains imbalanced classes.

### 11. Understanding the Confusion Matrix

A confusion matrix is a table that compares actual class labels with predicted class labels.

It helps identify the types of correct and incorrect predictions made by a classification model.

### Confusion Matrix Structure

| Actual / Predicted | Predicted 0 | Predicted 1 |
|---|---|---|
| Actual 0 | True Negative (TN) | False Positive (FP) |
| Actual 1 | False Negative (FN) | True Positive (TP) |

**True Negative (TN):** A retained customer is correctly predicted as retained.

**False Positive (FP):** A retained customer is incorrectly predicted as churned.

**False Negative (FN):** A churned customer is incorrectly predicted as retained.

**True Positive (TP):** A churned customer is correctly predicted as churned.

In Customer Churn Prediction, False Negatives are important because the company may fail to identify customers who are actually leaving.

### 12. Visualizing the Random Forest Confusion Matrix

```python
from sklearn.metrics import confusion_matrix
import seaborn as sns
import matplotlib.pyplot as plt

cm = confusion_matrix(y_test, y_pred_rf)

sns.heatmap(
    cm,
    annot=True,
    fmt="d",
    cmap="Blues",
    xticklabels=["Retained (0)", "Churned (1)"],
    yticklabels=["Retained (0)", "Churned (1)"]
)

plt.title("Random Forest Confusion Matrix")
plt.xlabel("Predicted Label")
plt.ylabel("Actual Label")
plt.show()
```

**Explanation:**

- `confusion_matrix()` creates the confusion matrix.
- `annot=True` displays the values inside the cells.
- `fmt="d"` displays integer values.
- `xticklabels` displays predicted class labels.
- `yticklabels` displays actual class labels.
- `sns.heatmap()` visualizes the matrix.

The confusion matrix helps understand how many retained and churned customers were correctly or incorrectly classified.

### 13. Understanding Precision

Precision measures how many of the customers predicted as churned actually churned.

**Formula:**

\[
\text{Precision}=\frac{TP}{TP+FP}
\]

**Example:**

If a model predicts 20 customers as churned and 16 of them actually churn, then:

Precision = 16 / 20 = 80%

High precision means that a greater proportion of customers flagged as churned are actually churned.

### 14. Understanding Recall

Recall measures how many actual churned customers were correctly identified by the model.

**Formula:**

\[
\text{Recall}=\frac{TP}{TP+FN}
\]

**Example:**

If 50 customers actually churned and the model correctly identifies 40 of them:

Recall = 40 / 50 = 80%

In customer churn prediction, recall is particularly useful because businesses may want to identify as many customers at risk of leaving as possible.

### 15. Understanding F1-Score

F1-score combines precision and recall into a single metric.

**Formula:**

\[
F1=2\times\frac{\text{Precision}\times\text{Recall}}
{\text{Precision}+\text{Recall}}
\]

F1-score is the harmonic mean of precision and recall.

It is useful when both precision and recall are important for evaluating a classification model.

### 16. Understanding Support

Support represents the number of actual samples belonging to each class in the dataset used for evaluation.

For example:

- Support for class 0 = Number of retained customers in the test dataset.
- Support for class 1 = Number of churned customers in the test dataset.

Support helps us understand how many observations were used to calculate the metrics for each class.

### 17. Generating the Classification Report

```python
from sklearn.metrics import classification_report

print(
    classification_report(
        y_test,
        y_pred_rf,
        target_names=["Retained (0)", "Churned (1)"]
    )
)
```

The classification report provides:

- Precision.
- Recall.
- F1-score.
- Support.

These metrics provide a more detailed evaluation of the model than accuracy alone.

### 18. Comparing Both Models Using a Table

```python
comparison = pd.DataFrame({
    "Model": ["Logistic Regression", "Random Forest"],
    "Accuracy": [acc_lr, acc_rf]
})

print(comparison)
```

This code creates a simple comparison table containing the accuracy scores of both models.

It helps compare the performance of the two classification algorithms.

### 19. Why Model Evaluation Is Important

Model evaluation helps determine whether a Machine Learning model is performing effectively.

It helps us:

- Measure prediction accuracy.
- Identify incorrect predictions.
- Understand model weaknesses.
- Compare different algorithms.
- Detect potential problems.
- Evaluate generalization to unseen data.

A model should not be selected only because it has the highest accuracy. Other metrics such as recall, precision and F1-score should also be considered.

### 20. Important Machine Learning Best Practices

- Use separate training and testing datasets.
- Avoid using test data during model training.
- Check for data leakage.
- Evaluate more than one performance metric.
- Use cross-validation for more reliable evaluation.
- Consider class imbalance.
- Tune model parameters when necessary.
- Keep preprocessing consistent between training and testing.

### 🧪 Practical Exercises

**Exercise 1: Split the Dataset**

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.20,
    random_state=42,
    stratify=y
)

print("Train:", X_train.shape)
print("Test:", X_test.shape)
```

**Exercise 2: Train Logistic Regression**

```python
from sklearn.linear_model import LogisticRegression

model_lr = LogisticRegression(max_iter=1000)

model_lr.fit(X_train, y_train)

print("Logistic Regression Trained")
```

**Exercise 3: Generate Logistic Regression Predictions**

```python
y_pred_lr = model_lr.predict(X_test)

print(y_pred_lr[:10])
```

**Exercise 4: Calculate Logistic Regression Accuracy**

```python
from sklearn.metrics import accuracy_score

acc_lr = accuracy_score(y_test, y_pred_lr)

print("Logistic Regression Accuracy:", acc_lr)
```

**Exercise 5: Train Random Forest**

```python
from sklearn.ensemble import RandomForestClassifier

model_rf = RandomForestClassifier(
    n_estimators=100,
    random_state=42
)

model_rf.fit(X_train, y_train)

print("Random Forest Trained")
```

**Exercise 6: Generate Random Forest Predictions**

```python
y_pred_rf = model_rf.predict(X_test)

print(y_pred_rf[:10])
```

**Exercise 7: Calculate Random Forest Accuracy**

```python
acc_rf = accuracy_score(y_test, y_pred_rf)

print("Random Forest Accuracy:", acc_rf)
```

**Exercise 8: Display the Confusion Matrix**

```python
from sklearn.metrics import confusion_matrix

cm = confusion_matrix(y_test, y_pred_rf)

print(cm)
```

**Exercise 9: Display the Classification Report**

```python
from sklearn.metrics import classification_report

print(classification_report(y_test, y_pred_rf))
```

**Exercise 10: Compare the Models**

```python
print("Logistic Regression:", acc_lr)
print("Random Forest:", acc_rf)
```

### 🤖 AI/ML Applications

Model training and evaluation are used in:

1. **Customer Churn Prediction:** Predicting which customers may leave a company.
2. **Email Spam Detection:** Classifying emails as spam or legitimate.
3. **Fraud Detection:** Identifying suspicious transactions.
4. **Loan Default Prediction:** Predicting borrowers who may fail to repay loans.
5. **Disease Classification:** Predicting possible diseases based on medical data.
6. **Sentiment Analysis:** Classifying customer reviews as positive or negative.

### 💡 Key Learnings

- Learned the concept of Machine Learning model training.
- Understood training and testing datasets.
- Applied an 80:20 train-test split.
- Trained Logistic Regression.
- Trained Random Forest Classifier.
- Generated predictions for test data.
- Calculated accuracy.
- Visualized a confusion matrix.
- Learned precision, recall, F1-score and support.
- Compared classification models.
- Understood the importance of proper model evaluation.

### 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Logistic Regression
- Random Forest
- Jupyter Notebook / Google Colab

### 📌 Conclusion

Day 29 focused on training and evaluating Machine Learning models for Customer Churn Prediction. I trained Logistic Regression and Random Forest classifiers and evaluated their performance using accuracy, confusion matrices and classification reports.

This session helped me understand how classification models learn from customer data, generate predictions and measure their performance.

Model evaluation is an important step in Machine Learning because it helps determine whether a model can make reliable predictions on unseen data.

---
**Day 29 Completed – Customer Churn Prediction: Model Training & Performance Evaluation** 🚀
