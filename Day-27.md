# 📅 Day 27 of AI/ML Training
## Customer Churn Prediction – NLP Fundamentals, Customer Feedback Analysis & TF-IDF

### 📌 Introduction

Today, I continued working on the Customer Churn Prediction project by exploring customer feedback and learning the fundamentals of Natural Language Processing (NLP).

Customer datasets often contain written feedback that provides information about customer satisfaction, complaints, service quality and customer experience. Unlike numerical data, text data cannot be directly used by most traditional Machine Learning algorithms.

Natural Language Processing (NLP) helps computers process and analyse human language. In this session, I explored customer feedback and learned how the TF-IDF technique converts text into numerical features that can be used by Machine Learning models.

### 🎯 Learning Objectives

- Understand the fundamentals of Natural Language Processing.
- Learn how text data can be used in Machine Learning.
- Explore customer feedback from retained and churned customers.
- Understand the concept of TF-IDF.
- Learn Term Frequency and Inverse Document Frequency.
- Convert customer feedback into numerical representations.
- Understand vocabulary, stop words and n-grams.

### 1. What Is Natural Language Processing (NLP)?

Natural Language Processing (NLP) is a field of Artificial Intelligence that enables computers to process, analyse and work with human language.

NLP allows computers to work with text data such as customer reviews, emails, messages, documents and feedback.

**Examples of NLP applications:**

- Sentiment analysis.
- Text classification.
- Spam detection.
- Chatbots.
- Language translation.
- Customer feedback analysis.

In the Customer Churn Prediction project, NLP helps us analyse customer feedback to identify words and expressions that may be related to customer satisfaction or dissatisfaction.

### 2. Understanding Customer Feedback

CustomerFeedback is a text-based feature containing written opinions and experiences of customers.

For example:

**Positive Feedback:**
- Customer support was very helpful and polite.
- Smooth connection and fair monthly prices.
- Excellent coverage and fast streaming experience.

**Negative Feedback:**
- Bad experience, moving to another provider soon.
- Cancel my subscription, worst customer care ever.
- Monthly charges are way too expensive for bad service.

Customer feedback can provide useful information about service quality, pricing, connectivity and customer satisfaction.

### 3. Loading and Displaying Customer Feedback

```python
import pandas as pd

df = pd.read_csv("customer_churn_nlp.csv")

print("First 5 Customer Feedback Entries:")
print(df["CustomerFeedback"].head())
```

This code loads the dataset and displays the first five customer feedback entries.

### 4. Comparing Feedback from Retained and Churned Customers

```python
print("--- Feedback from Retained Customers ---")

for text in df[df["Churn"] == 0]["CustomerFeedback"].head(3):
    print(text)

print("\n--- Feedback from Churned Customers ---")

for text in df[df["Churn"] == 1]["CustomerFeedback"].head(3):
    print(text)
```

**Explanation:**

- `df["Churn"] == 0` selects customers who stayed.
- `df["Churn"] == 1` selects customers who left.
- `.head(3)` displays the first three feedback entries from each group.
- The `for` loop prints each feedback entry separately.

This helps us observe how customer feedback may differ between retained and churned customers.

### 5. What Is TF-IDF?

**TF-IDF stands for Term Frequency–Inverse Document Frequency.**

TF-IDF is a text feature extraction technique used in NLP to convert words into numerical values.

It helps identify words that are relatively important in a document compared with the collection of documents.

In simple words, TF-IDF gives a higher importance to words that are useful for distinguishing documents and reduces the importance of words that appear frequently across many documents.

#### A. Term Frequency (TF)

Term Frequency measures how frequently a word appears in a particular document.

For example, if the word `service` appears multiple times in a customer review, its term frequency increases.

#### B. Inverse Document Frequency (IDF)

Inverse Document Frequency measures how uncommon a word is across a collection of documents.

Words that appear in many documents generally receive lower IDF values, while less common words may receive higher values.

#### C. TF-IDF

TF-IDF combines Term Frequency and Inverse Document Frequency to calculate a numerical importance score for a word.

**Formula:**

TF-IDF = TF × IDF

TF-IDF helps represent text using numerical values that Machine Learning algorithms can process.

### 6. Importing the TF-IDF Vectorizer

```python
from sklearn.feature_extraction.text import TfidfVectorizer
```

`TfidfVectorizer` is a Scikit-learn tool that converts text documents into TF-IDF feature vectors.

### 7. Applying TF-IDF to Customer Feedback

```python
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

**Explanation of Parameters:**

- `max_features=15`: Limits the vocabulary to at most 15 selected features.
- `stop_words="english"`: Removes common English words such as "the", "is" and "and".
- `ngram_range=(1, 2)`: Uses single words and two-word combinations.
- `fit_transform()`: Learns the vocabulary and transforms text into numerical features.

The resulting matrix contains TF-IDF values for the selected words and phrases.

### 8. Understanding N-grams

N-grams are combinations of consecutive words used as text features.

| N-gram Type | Example |
|---|---|
| Unigram | service |
| Bigram | customer support |
| Trigram | very good service |

The parameter `ngram_range=(1, 2)` allows the vectorizer to consider both individual words and two-word combinations.

This can help capture phrases such as `customer support`, `bad service` and `monthly charges`.

### 9. Understanding Stop Words

Stop words are commonly used words that may provide limited useful information for a particular text analysis task.

Examples include:

- The
- Is
- And
- A
- Of
- To

Removing stop words can reduce the number of text features and help focus on more informative words.

The `stop_words="english"` parameter in `TfidfVectorizer` removes a predefined collection of English stop words.

### 10. Displaying the TF-IDF Vocabulary

```python
print("Selected Vocabulary:")
print(tfidf_vectorizer.get_feature_names_out())
```

The `get_feature_names_out()` function displays the words and phrases selected by the TF-IDF vectorizer.

These selected words and phrases become the columns of the text feature matrix.

### 11. Understanding the TF-IDF Matrix

```python
print("TF-IDF Matrix Shape:", text_features.shape)
print("Number of Customers:", len(df))
```

The TF-IDF matrix represents each customer feedback entry as a numerical vector.

Each row corresponds to a customer feedback entry, and each column corresponds to a selected text feature.

For example, if 15 text features are selected, each feedback entry is represented using up to 15 numerical values.

The matrix is generally stored in sparse format, which saves memory by storing non-zero values efficiently.

### 12. Converting the TF-IDF Matrix into a Dense Array

```python
text_features_dense = text_features.toarray()

print(text_features_dense[:5])
```

The `toarray()` function converts the sparse matrix into a regular NumPy array.

This can make it easier to inspect the values, but dense arrays may consume more memory when datasets or vocabularies become large.

### 13. Understanding the Limitations of TF-IDF

- TF-IDF represents text numerically but does not fully understand the meaning of sentences.
- It does not automatically understand sarcasm or context.
- Similar words may be treated as separate features.
- It does not automatically identify positive or negative sentiment.
- Its results depend on the vocabulary and preprocessing choices.

### 🧪 Practical Exercises

**Exercise 1: Display the First Five Customer Reviews**

```python
print(df["CustomerFeedback"].head())
```

**Exercise 2: Count the Number of Customer Reviews**

```python
print("Total Reviews:", df["CustomerFeedback"].count())
```

**Exercise 3: Display Feedback from Churned Customers**

```python
print(df[df["Churn"] == 1]["CustomerFeedback"].head(5))
```

**Exercise 4: Display Feedback from Retained Customers**

```python
print(df[df["Churn"] == 0]["CustomerFeedback"].head(5))
```

**Exercise 5: Apply TF-IDF with 10 Features**

```python
from sklearn.feature_extraction.text import TfidfVectorizer

vectorizer = TfidfVectorizer(max_features=10)

features = vectorizer.fit_transform(
    df["CustomerFeedback"]
)

print("TF-IDF Shape:", features.shape)
```

**Exercise 6: Display the Selected Vocabulary**

```python
print(vectorizer.get_feature_names_out())
```

**Exercise 7: Convert the TF-IDF Matrix into an Array**

```python
features_dense = features.toarray()

print(features_dense[:5])
```

### 💡 Key Learnings

- Learned the fundamentals of Natural Language Processing.
- Understood the importance of customer feedback in churn prediction.
- Compared feedback from retained and churned customers.
- Learned the concept of TF-IDF.
- Understood Term Frequency and Inverse Document Frequency.
- Learned how to use `TfidfVectorizer`.
- Understood stop words and n-grams.
- Converted customer feedback into numerical features.

### 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLP
- TF-IDF
- Jupyter Notebook / Google Colab

### 📌 Conclusion

Day 27 focused on Natural Language Processing and text feature extraction for the Customer Churn Prediction project. I explored customer feedback and learned how TF-IDF converts text into numerical representations.

This session helped me understand how text data can be used alongside other customer information to improve Machine Learning analysis and prediction.

---
**Day 27 Completed – Customer Churn Prediction: NLP Fundamentals & TF-IDF** 🚀
