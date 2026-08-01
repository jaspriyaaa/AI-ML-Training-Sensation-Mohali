
# 📊 Day 18 – Random Forests: Feature Importance & Classifier Comparison

## 📌 Overview

Day 18 focused on analyzing Random Forest performance, understanding Feature Importance, and comparing different Machine Learning classifiers. Using the Titanic Survival Prediction dataset, I explored how Random Forest identifies important features, compared its feature importance with Logistic Regression coefficients, and evaluated multiple classification models to understand their performance.

---

# 🎯 Learning Objectives

- Understand Feature Importance in Random Forest.
- Learn Gini Importance (Mean Decrease in Impurity).
- Analyze important features in a dataset.
- Understand Logistic Regression coefficients.
- Compare Random Forest with Logistic Regression.
- Compare multiple Machine Learning classifiers.
- Evaluate classifiers using testing accuracy.

---

# 🌳 Section 1: Feature Importance in Random Forest

Random Forest provides a feature importance score that helps identify which features contribute most to the model's predictions.

Feature Importance is commonly calculated using **Gini Importance (Mean Decrease in Impurity)**, which measures how much a feature contributes to reducing impurity across the trees in the forest.

### Why Feature Importance is Useful?

- Identifies influential features.
- Helps understand model behavior.
- Supports feature selection.
- Improves model interpretability.
- Helps analyze relationships between input features and predictions.

---

# 📈 Section 2: Trees vs. Logistic Regression Feature Analysis

The notebook compares the feature importance scores of Random Forest with the coefficients of Logistic Regression.

### Random Forest Feature Importance

- Measures the contribution of features to impurity reduction across the trees.
- Helps identify the most influential features in the model.

### Logistic Regression Coefficients

- Represent the direction and strength of the relationship between features and the predicted outcome.
- Positive coefficients increase the predicted log-odds of the positive class.
- Negative coefficients decrease the predicted log-odds of the positive class.

### Comparison

The notebook uses a comparison table to analyze:

- Random Forest Feature Importance.
- Logistic Regression Coefficients.

This comparison helps understand how different algorithms interpret the importance and influence of features.

---

# 📊 Section 3: Grand Classifier Comparison

The notebook compares the performance of three Machine Learning classification models:

- **Logistic Regression**
- **Tuned Decision Tree**
- **Random Forest**

Each model is evaluated using **Testing Accuracy** to determine how well it performs on unseen data.

### Purpose of Model Comparison

- Understand the performance of different classifiers.
- Compare traditional and ensemble learning algorithms.
- Identify the model with the best testing performance.
- Understand the importance of selecting an appropriate algorithm.

The comparison demonstrates how different Machine Learning algorithms can produce different results on the same dataset.

---

# 📌 Key Learnings

- Random Forest provides feature importance scores.
- Gini Importance measures impurity reduction.
- Logistic Regression coefficients indicate the direction and influence of features.
- Different algorithms interpret features differently.
- Comparing classifiers helps select an appropriate model.
- Testing accuracy helps evaluate model performance on unseen data.
- Ensemble learning can improve prediction stability and generalization.

---

# 💡 Skills Learned

- Feature Importance Analysis
- Gini Importance
- Logistic Regression Coefficients
- Model Interpretability
- Classifier Comparison
- Model Evaluation
- Testing Accuracy Analysis
- Machine Learning Model Selection

---

# 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# ✅ Conclusion

Day 18 focused on Feature Importance analysis and comparing Machine Learning classifiers. I analyzed Random Forest feature importance, compared it with Logistic Regression coefficients, and evaluated Logistic Regression, Tuned Decision Tree, and Random Forest using testing accuracy. This session strengthened my understanding of model interpretability, evaluation, and classifier selection.
