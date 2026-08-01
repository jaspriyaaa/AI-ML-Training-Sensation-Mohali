# 📅 Day 30 of AI/ML Training
## Customer Churn Prediction – Feature Importance, Risk Analysis & Live Prediction

### 📌 Introduction

Today, I worked on the final stages of my Customer Churn Prediction project by analysing feature importance and developing a simple customer churn prediction function.

After training and evaluating the Logistic Regression and Random Forest models, I explored how different input features contribute to Random Forest predictions. I also developed a function that accepts customer details, processes customer feedback using the previously fitted TF-IDF vectorizer, and predicts the probability of churn.

This session helped me understand how Machine Learning predictions can be used to support business decisions and customer retention strategies.

### 🎯 Learning Objectives

- Understand Feature Importance in Random Forest.
- Identify influential features in the churn prediction model.
- Visualize feature importance scores.
- Understand how trained models predict new observations.
- Transform new customer feedback using an existing TF-IDF vectorizer.
- Prepare new customer data using the training feature structure.
- Generate churn probabilities.
- Categorize predicted churn risk.
- Explore possible customer retention actions.

### 1. What Is Feature Importance?

Feature Importance is a technique used to understand which input features contribute most to a Machine Learning model's predictions.

In the Customer Churn Prediction project, the model uses different customer features, including:

- Tenure.
- MonthlyCharges.
- SupportTickets.
- Contract.
- CustomerFeedback-derived TF-IDF features.

Random Forest provides feature importance scores based on how features contribute to reducing impurity across the trees.

A higher score generally indicates that a feature contributed more to the tree-based splitting process.

However, feature importance does not prove that a feature causes customer churn. It only describes how the trained model uses features.

### 2. Extracting Feature Importance from Random Forest

```python
import pandas as pd

feature_importances = pd.Series(
    model_rf.feature_importances_,
    index=X.columns
)

print("Feature Importance:")
print(feature_importances.sort_values(ascending=False))
```

**Explanation:**

- `model_rf.feature_importances_` returns the feature importance scores calculated by the trained Random Forest model.
- `pd.Series()` associates each importance score with its feature name.
- `X.columns` provides the names of the features used during training.
- `sort_values(ascending=False)` sorts the features from highest to lowest importance.

This helps identify which features the model relied on more heavily.

### 3. Selecting the Top 10 Important Features

```python
top_features = feature_importances.sort_values(
    ascending=False
).head(10)

print("Top 10 Features:")
print(top_features)
```

This code selects the ten features with the highest importance scores.

The results depend on the trained model and dataset.

### 4. Visualizing Feature Importance

```python
import matplotlib.pyplot as plt
import seaborn as sns

sns.barplot(
    x=top_features.values,
    y=top_features.index
)

plt.title("Top 10 Important Features for Customer Churn")
plt.xlabel("Feature Importance Score")
plt.ylabel("Feature Name")
plt.tight_layout()
plt.show()
```

**Explanation:**

- `sns.barplot()` creates a horizontal bar chart.
- `top_features.values` contains the importance scores.
- `top_features.index` contains the feature names.
- `plt.tight_layout()` adjusts the chart layout.

This visualization makes it easier to compare the relative importance of different features.

### 5. Understanding Feature Importance Results

After running the code, we can examine which features receive the highest importance scores.

For example, the model may assign importance to features related to:

- Customer tenure.
- Monthly charges.
- Support tickets.
- Contract type.
- Words or phrases extracted from customer feedback.

The actual results must be obtained by running the trained model.

**Why is Feature Importance useful?**

- Helps understand model behaviour.
- Identifies influential features.
- Supports business analysis.
- Helps investigate customer churn patterns.
- Provides insights for customer retention strategies.

### 6. Understanding Live Prediction

Live prediction refers to using a trained Machine Learning model to generate predictions for new data that was not part of the original training dataset.

In this project, the prediction function accepts customer details and estimates the probability that the customer will churn.

The function accepts:

| Input | Description |
|---|---|
| Tenure | Number of months the customer has stayed |
| MonthlyCharges | Monthly amount paid |
| SupportTickets | Number of support requests |
| Contract Type | Customer's contract category |
| Feedback | Written customer feedback |

The new customer data must be transformed into the same feature structure used during model training.

### 7. Preparing the Prediction Function

The prediction function uses:

- The trained Random Forest model.
- The existing TF-IDF vectorizer.
- The feature names created during feature engineering.
- The feature columns used when training the model.

**Important:** The model, vectorizer and training feature structure must already be available in the same Python environment. The preprocessing and model training steps from earlier days must have been executed.

### 8. Creating a Customer Churn Prediction Function

```python
def predict_customer_churn(
    tenure,
    monthly_charges,
    support_tickets,
    contract_type,
    feedback_text
):

    # Prepare numerical and categorical features
    input_dict = {
        "Tenure": [tenure],
        "MonthlyCharges": [monthly_charges],
        "SupportTickets": [support_tickets],
        "Contract_One year": [
            1 if contract_type == "One year" else 0
        ],
        "Contract_Two year": [
            1 if contract_type == "Two year" else 0
        ]
    }

    # Convert new feedback into TF-IDF features
    text_vectorized = tfidf_vectorizer.transform(
        [feedback_text]
    ).toarray()

    # Add text features to the input dictionary
    for i, col_name in enumerate(text_feature_names):
        input_dict[col_name] = [text_vectorized[0][i]]

    # Create a DataFrame
    df_input = pd.DataFrame(input_dict)

    # Match the training feature columns
    df_input = df_input.reindex(
        columns=X.columns,
        fill_value=0
    )

    # Generate churn probability
    churn_prob = model_rf.predict_proba(
        df_input
    )[0][1]

    # Generate prediction
    prediction = model_rf.predict(df_input)[0]

    # Display customer details
    print("=" * 55)
    print("CUSTOMER CHURN PREDICTION REPORT")
    print("=" * 55)

    print(f"Tenure: {tenure} months")
    print(f"Monthly Charges: ${monthly_charges:.2f}")
    print(f"Support Tickets: {support_tickets}")
    print(f"Contract Type: {contract_type}")
    print(f"Feedback: {feedback_text}")

    print(f"Churn Probability: {churn_prob * 100:.2f}%")

    if prediction == 1:
        print("Predicted Status: Churned")
    else:
        print("Predicted Status: Retained")

    print("=" * 55)

    return churn_prob, prediction
```

### 9. Understanding the Prediction Function

**A. Preparing Numerical and Contract Features**

The function creates a dictionary containing numerical features and encoded contract categories.

```python
input_dict = {
    "Tenure": [tenure],
    "MonthlyCharges": [monthly_charges],
    "SupportTickets": [support_tickets],
    "Contract_One year": [
        1 if contract_type == "One year" else 0
    ],
    "Contract_Two year": [
        1 if contract_type == "Two year" else 0
    ]
}
```

This converts the customer information into a structured format.

**B. Transforming Customer Feedback**

```python
text_vectorized = tfidf_vectorizer.transform(
    [feedback_text]
).toarray()
```

The previously fitted TF-IDF vectorizer transforms new customer feedback into numerical features.

We use `transform()` instead of `fit_transform()` because the vocabulary must remain consistent with the model's training data.

**C. Adding Text Features**

```python
for i, col_name in enumerate(text_feature_names):
    input_dict[col_name] = [text_vectorized[0][i]]
```

This code adds the numerical text values to the input dictionary using the corresponding feature names.

**D. Creating the Input DataFrame**

```python
df_input = pd.DataFrame(input_dict)
```

The dictionary is converted into a Pandas DataFrame containing one customer record.

**E. Matching Training Feature Columns**

```python
df_input = df_input.reindex(
    columns=X.columns,
    fill_value=0
)
```

This ensures that the new customer data has the same feature columns and order as the training data.

Missing columns are filled with zero.

This is important because the trained model expects a specific feature structure.

**F. Predicting Churn Probability**

```python
churn_prob = model_rf.predict_proba(
    df_input
)[0][1]
```

`predict_proba()` returns estimated probabilities for each class.

- `[0]` selects the first customer record.
- `[1]` selects the probability associated with class 1, which represents churn.

**G. Predicting the Final Class**

```python
prediction = model_rf.predict(df_input)[0]
```

The `predict()` function returns the predicted class.

- `0` = Retained.
- `1` = Churned.

### 10. Testing the Prediction Function

#### Test Case 1: Customer with Possible Warning Signs

```python
probability, prediction = predict_customer_churn(
    tenure=2,
    monthly_charges=95.50,
    support_tickets=5,
    contract_type="Month-to-month",
    feedback_text=(
        "Terrible internet speed, disconnects constantly! "
        "Overpriced charges."
    )
)

print("Probability:", probability)
print("Prediction:", prediction)
```

This test provides a customer with a short tenure, multiple support tickets and negative feedback.

The model will calculate the prediction using the patterns learned during training.

#### Test Case 2: Customer with Positive Feedback

```python
probability, prediction = predict_customer_churn(
    tenure=36,
    monthly_charges=45.00,
    support_tickets=0,
    contract_type="Two year",
    feedback_text=(
        "Love the service, smooth connection and "
        "very helpful customer care!"
    )
)

print("Probability:", probability)
print("Prediction:", prediction)
```

This test provides a customer with longer tenure, fewer support tickets and positive feedback.

The actual prediction and probability must be obtained by running the model.

### 11. Understanding Churn Probability

Churn probability represents the estimated probability assigned by the model to class 1.

For example:

| Probability | Interpretation |
|---|---|
| 0.20 | Estimated churn probability of 20% |
| 0.50 | Estimated churn probability of 50% |
| 0.85 | Estimated churn probability of 85% |

These probabilities are model estimates, not guarantees.

A model may produce a probability of 85%, but that does not mean the customer will definitely leave.

The reliability of probabilities depends on model performance and calibration.

### 12. Creating a Simple Risk Categorization

Instead of using only a binary prediction, we can create simple risk categories based on estimated churn probability.

For this demonstration:

- Below 30% → Lower predicted risk.
- 30% to below 60% → Moderate predicted risk.
- 60% and above → Higher predicted risk.

These thresholds are illustrative and should ideally be selected using validation results and business requirements.

```python
def categorize_churn_risk(probability):

    if probability < 0.30:
        return "Lower Risk"

    elif probability < 0.60:
        return "Moderate Risk"

    else:
        return "Higher Risk"
```

**Testing the Risk Categorization**

```python
sample_probability = 0.75

risk_category = categorize_churn_risk(
    sample_probability
)

print("Risk Category:", risk_category)
```

This example uses a hypothetical probability of 0.75 to demonstrate how risk categories are assigned.

### 13. Generating Simple Retention Recommendations

A prediction system can provide suggestions based on the risk category.

```python
def retention_recommendation(risk_category):

    if risk_category == "Higher Risk":
        return (
            "Review customer complaints, resolve service issues "
            "and consider a suitable retention strategy."
        )

    elif risk_category == "Moderate Risk":
        return (
            "Monitor customer satisfaction and provide "
            "proactive support."
        )

    else:
        return (
            "Continue providing reliable service "
            "and maintain customer satisfaction."
        )
```

**Example**

```python
risk_category = categorize_churn_risk(0.75)

recommendation = retention_recommendation(
    risk_category
)

print("Risk:", risk_category)
print("Recommendation:", recommendation)
```

This creates a simple rule-based recommendation system based on the estimated risk category.

### 14. Understanding Customer Retention Strategies

Businesses may use churn predictions to identify customers who need additional support.

Possible strategies include:

- Resolving customer complaints.
- Improving service quality.
- Offering suitable plans.
- Providing timely customer support.
- Reviewing pricing concerns.
- Conducting customer satisfaction surveys.

The prediction system should support business decisions rather than automatically make decisions about customers.

### 15. Limitations of Feature Importance and Churn Prediction

- Feature importance does not prove causation.
- Important features may be correlated with one another.
- Random Forest importance can be biased toward certain types of features.
- Churn probability may not be well calibrated.
- Prediction quality depends on the training data.
- Customer behaviour may change over time.
- New feedback may contain words that are not represented in the fitted TF-IDF vocabulary.

Understanding these limitations is important when using Machine Learning in real-world applications.

### 🧪 Practical Exercises

**Exercise 1: Display the Top Five Features**

```python
print(
    feature_importances.sort_values(
        ascending=False
    ).head(5)
)
```

**Exercise 2: Display All Feature Importance Scores**

```python
print(feature_importances)
```

**Exercise 3: Visualize the Top Five Features**

```python
top_5_features = feature_importances.sort_values(
    ascending=False
).head(5)

sns.barplot(
    x=top_5_features.values,
    y=top_5_features.index
)

plt.title("Top 5 Customer Churn Features")
plt.xlabel("Importance Score")
plt.ylabel("Feature")
plt.show()
```

**Exercise 4: Predict Churn Probability**

```python
probability, prediction = predict_customer_churn(
    tenure=12,
    monthly_charges=70.00,
    support_tickets=2,
    contract_type="One year",
    feedback_text="Good service but pricing could be better."
)

print("Churn Probability:", probability)
print("Predicted Class:", prediction)
```

**Exercise 5: Categorize Customer Risk**

```python
risk = categorize_churn_risk(probability)

print("Risk Category:", risk)
```

**Exercise 6: Generate a Retention Recommendation**

```python
recommendation = retention_recommendation(risk)

print("Retention Recommendation:", recommendation)
```

### 💡 Key Learnings

- Learned the concept of Feature Importance.
- Extracted importance scores from Random Forest.
- Visualized influential customer features.
- Used a trained model to predict new customers.
- Transformed new customer feedback using TF-IDF.
- Prepared customer features in the training format.
- Generated churn probabilities.
- Created simple churn risk categories.
- Generated basic customer retention recommendations.
- Understood limitations of model interpretation and prediction.

### 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Random Forest Classifier
- TF-IDF
- Jupyter Notebook / Google Colab

### 📌 Conclusion

Day 30 focused on Feature Importance, customer risk analysis and live prediction for the Customer Churn Prediction project. I analysed feature importance scores using Random Forest, developed a prediction function for new customer records and used the trained TF-IDF vectorizer to process customer feedback.

I also explored churn probability, simple risk categorization and customer retention recommendations.

This session completed the main learning stages of the Customer Churn Prediction project, from dataset exploration and feature engineering to model training, evaluation and prediction.

---
**Day 30 Completed – Customer Churn Prediction: Feature Importance & Live Prediction** 🚀
