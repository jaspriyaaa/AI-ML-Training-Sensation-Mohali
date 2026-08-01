# 📅 Day 28 of AI/ML Training
## Customer Churn Prediction – Feature Engineering, Encoding & Feature Fusion

### 📌 Introduction

Today, I continued working on the Customer Churn Prediction project by performing feature engineering and data transformation.

The customer dataset contains different types of data, including numerical features, categorical features and text-based customer feedback. Machine Learning algorithms generally require input data in numerical form.

In this session, I learned how to encode categorical variables, select numerical features, convert customer feedback into TF-IDF features, and combine different feature types into a single feature matrix.

This process helps prepare customer data for Machine Learning model training.

### 🎯 Learning Objectives

- Understand the concept of Feature Engineering.
- Learn why data transformation is required.
- Encode categorical features using One-Hot Encoding.
- Select relevant numerical features.
- Convert text data into numerical features using TF-IDF.
- Combine numerical, categorical and text features.
- Create the input feature matrix `X` and target variable `y`.

### 1. What Is Feature Engineering?

Feature Engineering is the process of selecting, transforming or creating features from raw data to make it suitable for Machine Learning models.

Raw data may contain numerical values, categories or text. Feature engineering helps convert this information into a format that algorithms can use.

**Why is Feature Engineering important?**

- Converts raw data into model-ready features.
- Helps represent data in a suitable format.
- Makes categorical and text data usable by many ML algorithms.
- Helps improve model performance when useful features are constructed.
- Supports better analysis and prediction.

### 2. Understanding the Different Feature Types

The Customer Churn dataset contains different types of features.

| Feature | Data Type | Description |
|---|---|---|
| Tenure | Numerical | Number of months a customer has stayed |
| MonthlyCharges | Numerical | Monthly amount charged |
| SupportTickets | Numerical | Number of support requests |
| Contract | Categorical | Type of customer contract |
| CustomerFeedback | Text | Written customer feedback |
| Churn | Target | Whether the customer stayed or left |

Numerical, categorical and text data need different preprocessing techniques before they can be combined into a Machine Learning feature matrix.

### 3. Selecting Numerical Features

The project uses three numerical features:

- Tenure
- MonthlyCharges
- SupportTickets

```python
df_numeric = df[
    ["Tenure", "MonthlyCharges", "SupportTickets"]
]

print(df_numeric.head())
```

**Explanation:**

- `Tenure` represents the number of months the customer has stayed.
- `MonthlyCharges` represents the customer's monthly payment.
- `SupportTickets` represents the number of support requests.

These features provide numerical information about customer behaviour.

### 4. Understanding Categorical Encoding

Categorical features contain labels or categories rather than numerical values.

For example, the `Contract` column may contain:

- Month-to-month
- One year
- Two year

Most traditional Machine Learning algorithms cannot directly process these text categories. Therefore, we convert them into numerical representations.

This process is called Categorical Encoding.

### 5. One-Hot Encoding Using Pandas

One-Hot Encoding converts categorical values into separate numerical columns containing 0 and 1.

```python
df_contract_encoded = pd.get_dummies(
    df[["Contract"]],
    drop_first=True,
    dtype=int
)

print(df_contract_encoded.head())
print(df_contract_encoded.columns)
```

**Explanation:**

- `pd.get_dummies()` converts categorical values into binary columns.
- `drop_first=True` removes one category to use it as a reference category.
- `dtype=int` creates integer values of 0 and 1.

For example, if the dataset contains three contract types, two dummy columns may be created when `drop_first=True`.

### 6. Understanding One-Hot Encoding with an Example

Suppose the Contract column contains three categories:

| Contract |
|---|
| Month-to-month |
| One year |
| Two year |

After One-Hot Encoding with `drop_first=True`, the output may look like this:

| Contract_One year | Contract_Two year |
|---:|---:|
| 0 | 0 |
| 1 | 0 |
| 0 | 1 |

Here, Month-to-month acts as the reference category.

- `0, 0` represents Month-to-month.
- `1, 0` represents One year.
- `0, 1` represents Two year.

The actual column names and category order depend on the categories present in the dataset.

### 7. Converting Customer Feedback into TF-IDF Features

Text data also needs to be converted into numerical features.

```python
from sklearn.feature_extraction.text import TfidfVectorizer

tfidf_vectorizer = TfidfVectorizer(
    max_features=15,
    stop_words="english",
    ngram_range=(1, 2)
)

text_features = tfidf_vectorizer.fit_transform(
    df["CustomerFeedback"]
)

print("Text Feature Shape:", text_features.shape)
```

**Explanation:**

- `max_features=15` selects at most 15 text features.
- `stop_words="english"` removes common English stop words.
- `ngram_range=(1, 2)` allows individual words and two-word phrases.
- `fit_transform()` learns the vocabulary and converts text into numerical values.

The resulting text feature matrix contains numerical representations of customer feedback.

### 8. Creating Readable Text Feature Names

```python
text_feature_names = [
    f"text_{word}"
    for word in tfidf_vectorizer.get_feature_names_out()
]

print(text_feature_names)
```

This code adds the prefix `text_` to the selected words and phrases.

For example:

- `service` becomes `text_service`.
- `customer support` becomes `text_customer support`.

These names make it easier to identify text features in the final dataset.

### 9. Converting Text Features into a DataFrame

```python
text_features_dense = text_features.toarray()

df_text_encoded = pd.DataFrame(
    text_features_dense,
    columns=text_feature_names,
    index=df.index
)

print(df_text_encoded.head())
```

**Explanation:**

- `toarray()` converts the sparse TF-IDF matrix into a dense NumPy array.
- `pd.DataFrame()` converts the array into a DataFrame.
- `columns=text_feature_names` assigns readable column names.
- `index=df.index` preserves the original row indices.

This allows the text features to be combined with other DataFrame features.

### 10. Understanding Feature Fusion

Feature Fusion is the process of combining features from different sources or types into a single feature representation.

In this project, we combine:

- Numerical features.
- Categorical features.
- Text-based TF-IDF features.

By combining these features, the Machine Learning model can use multiple types of customer information to predict churn.

### 11. Combining Numerical, Categorical and Text Features

```python
X = pd.concat(
    [df_numeric, df_contract_encoded, df_text_encoded],
    axis=1
)

print("Feature Matrix Shape:", X.shape)
print("\nFirst 5 Rows:")
print(X.head())
```

**Explanation:**

- `df_numeric` contains numerical customer features.
- `df_contract_encoded` contains encoded contract features.
- `df_text_encoded` contains numerical text features.
- `pd.concat(..., axis=1)` combines all feature columns horizontally.

The final feature matrix `X` contains the input features used by the Machine Learning model.

### 12. Creating the Target Variable

The target variable represents the output that the Machine Learning model is expected to predict.

In this project, the target variable is `Churn`.

```python
y = df["Churn"]

print("Target Shape:", y.shape)
print(y.head())
```

**Explanation:**

- `y` contains the churn labels.
- `0` represents a retained customer.
- `1` represents a churned customer.

The model learns from the input features in `X` to predict the values in `y`.

### 13. Checking the Final Feature Matrix

```python
print("Feature Matrix X Shape:", X.shape)
print("Target Variable y Shape:", y.shape)

print("\nFeature Columns:")
print(list(X.columns))
```

**Output reported in the training material:**

```text
Combined Feature Matrix X Shape: (500, 20)
Target Shape: (500,)
```

This reported output means:

- `X` contains 500 customer records.
- `X` contains 20 input features.
- `y` contains 500 target values.

The number of features depends on the selected numerical features, encoded contract categories and TF-IDF vocabulary. The reported output has not been independently verified against the CSV file.

### 14. Understanding the Machine Learning Input

In supervised Machine Learning, the model generally uses two important components:

| Component | Description |
|---|---|
| X | Input features used to make predictions |
| y | Target variable that the model learns to predict |

For this project:

- `X` contains customer tenure, monthly charges, support tickets, contract encoding and TF-IDF text features.
- `y` contains the customer churn labels.

The model will use these input features to learn patterns associated with customer churn.

### 15. Important Note: Data Leakage Prevention

The code above demonstrates feature engineering on the complete dataset for learning purposes.

However, when building a model for proper evaluation, the dataset should first be divided into training and testing sets.

TF-IDF vocabulary learning, feature scaling and other transformations should be fitted using the training data only. The fitted transformations should then be applied to the test data.

This prevents information from the test dataset from influencing the training process.

In practical Machine Learning projects, a Scikit-learn Pipeline and ColumnTransformer can help organize these preprocessing steps safely.

### 🧪 Practical Exercises

**Exercise 1: Display Numerical Features**

```python
print(df_numeric.head())
```

**Exercise 2: Encode the Contract Column**

```python
encoded_contract = pd.get_dummies(
    df[["Contract"]],
    drop_first=True,
    dtype=int
)

print(encoded_contract.head())
```

**Exercise 3: Apply TF-IDF to Customer Feedback**

```python
from sklearn.feature_extraction.text import TfidfVectorizer

vectorizer = TfidfVectorizer(max_features=10)

features = vectorizer.fit_transform(
    df["CustomerFeedback"]
)

print("TF-IDF Shape:", features.shape)
```

**Exercise 4: Display the Text Feature Names**

```python
print(vectorizer.get_feature_names_out())
```

**Exercise 5: Combine Numerical and Categorical Features**

```python
combined_features = pd.concat(
    [df_numeric, encoded_contract],
    axis=1
)

print(combined_features.head())
```

**Exercise 6: Combine All Features**

```python
X = pd.concat(
    [df_numeric, df_contract_encoded, df_text_encoded],
    axis=1
)

y = df["Churn"]

print("X Shape:", X.shape)
print("y Shape:", y.shape)
```

**Exercise 7: Display the Feature Matrix Columns**

```python
print(list(X.columns))
```

### 💡 Key Learnings

- Learned the concept of Feature Engineering.
- Understood why categorical and text data need transformation.
- Selected numerical features for model preparation.
- Applied One-Hot Encoding to the Contract column.
- Converted customer feedback into TF-IDF features.
- Combined different feature types using Pandas.
- Created the input feature matrix `X`.
- Created the target variable `y`.
- Understood the importance of avoiding data leakage.

### 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TF-IDF
- One-Hot Encoding
- Feature Engineering
- Jupyter Notebook / Google Colab

### 📌 Conclusion

Day 28 focused on Feature Engineering and data transformation for the Customer Churn Prediction project. I selected numerical features, encoded categorical data, converted customer feedback into TF-IDF features and combined different feature types into a single feature matrix.

The final input matrix `X` and target variable `y` form the foundation for the next stage of Machine Learning, where the dataset can be split, further preprocessed and used to train a churn prediction model.

---
**Day 28 Completed – Customer Churn Prediction: Feature Engineering & Feature Fusion** 🚀
