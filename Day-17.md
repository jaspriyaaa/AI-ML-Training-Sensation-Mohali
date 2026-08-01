
# 🌲 Day 17 – Random Forests: Fundamentals & Implementation

## 📌 Overview

Day 17 focused on **Random Forests**, an advanced ensemble learning algorithm that combines multiple Decision Trees to produce more accurate and reliable predictions. Unlike a single Decision Tree, Random Forest builds several trees using different subsets of the training data and combines their predictions through majority voting.

In this session, I learned the fundamentals of Ensemble Learning, Bootstrap Aggregation (Bagging), Random Feature Selection, and how Random Forest works. I also trained a Random Forest classifier on the Titanic Survival Prediction dataset.

---

# 🎯 Learning Objectives

- Understand the concept of Ensemble Learning.
- Learn about Random Forests.
- Understand Bootstrap Aggregation (Bagging).
- Learn Random Feature Selection.
- Understand Majority Voting.
- Train a Random Forest classifier.
- Evaluate the model's performance.

---

# 🌳 Section 1: Ensemble Methods — Random Forests

Random Forest is an **ensemble learning algorithm** that builds multiple Decision Trees instead of relying on a single tree. Each tree is trained independently, and the final prediction is obtained by combining the predictions of all trees.

This approach reduces overfitting, improves generalization, and produces more reliable predictions.

## 🔄 Working Process of Random Forest

### 1️⃣ Bootstrap Sampling (Bagging)

Each Decision Tree is trained on a different random subset of the training dataset. These subsets are created by sampling the data **with replacement**, meaning the same sample may appear multiple times while some samples may not be selected.

This process introduces diversity among the trees and helps reduce model variance.

### 2️⃣ Random Feature Selection

Instead of considering all available features at every split, Random Forest randomly selects a subset of features.

This allows different trees to learn different patterns from the data, making the overall model more robust.

### 3️⃣ Majority Voting

After all Decision Trees make their predictions, Random Forest combines the results using **majority voting**.

The class that receives the highest number of votes becomes the final prediction.

---

# ✅ Advantages of Random Forest

- Higher prediction accuracy.
- Lower model variance.
- Better generalization on unseen data.
- Reduced risk of overfitting compared to an unconstrained single Decision Tree.
- More stable and reliable predictions.
- Works effectively on many complex datasets.
- Provides feature importance for model interpretation.

---

# 🌲 Section 2: Fitting a Random Forest Classifier

The notebook trains a Random Forest model using the `RandomForestClassifier` from Scikit-learn.

## ⚙️ Model Configuration

- **n_estimators = 100**
  - Builds 100 Decision Trees.

- **max_depth = 5**
  - Restricts the maximum depth of each tree to control complexity.

- **random_state = 42**
  - Ensures reproducible results.

- **n_jobs = -1**
  - Utilizes all available CPU cores for faster training.

---

# 📊 Section 3: Model Evaluation

After training, the model performance is evaluated using different metrics.

### Evaluation Metrics

- **Training Accuracy**
  - Measures how well the model performs on the training dataset.

- **Testing Accuracy**
  - Evaluates the model on unseen test data.

- **Cross-validation Accuracy**
  - Evaluates the model's generalization ability across multiple data splits.

- **Predicted Probabilities**
  - Estimates the probability of a passenger belonging to each class.

- **Confusion Matrix**
  - Displays correct and incorrect classifications for a detailed evaluation of model performance.

The evaluation helps understand how well the Random Forest model predicts passenger survival and generalizes to unseen data.

---

# 📈 Key Learnings

- Random Forest is an ensemble learning algorithm.
- It combines multiple Decision Trees.
- Bootstrap Sampling creates different training subsets.
- Random Feature Selection introduces diversity among trees.
- Majority Voting combines predictions.
- Random Forest helps reduce variance and overfitting.
- Ensemble methods can improve prediction reliability.

---

# 💡 Skills Learned

- Ensemble Learning
- Random Forest Classifier
- Bootstrap Aggregation (Bagging)
- Random Feature Selection
- Majority Voting
- Model Training
- Model Evaluation
- Cross Validation
- Confusion Matrix Analysis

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

Day 17 focused on understanding and implementing Random Forests, an important ensemble learning algorithm in Machine Learning. I learned how Bootstrap Sampling, Random Feature Selection, and Majority Voting work together to improve model reliability and generalization. I also trained and evaluated a Random Forest classifier using the Titanic Survival Prediction dataset.
