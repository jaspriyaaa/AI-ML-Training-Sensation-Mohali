
# 🌳 Day 15: Decision Trees – Fundamentals & Implementation

> **AI/ML Training Program – Day 15**
>
> Today, I learned the fundamentals of **Decision Trees**, a supervised machine learning algorithm used for classification and regression tasks. Using the Titanic Survival Prediction dataset, I explored how Decision Trees work, how they split data using Gini Impurity, and how to train and visualize a Decision Tree classifier.

---

## 📌 Learning Objectives

- Understand the fundamentals of Decision Trees.
- Learn how Decision Trees make decisions.
- Understand how data is split into smaller subsets.
- Learn about Gini Impurity.
- Train a Decision Tree classifier.
- Visualize the structure of a Decision Tree.

---

## 📂 Dataset

**Dataset Used:** Titanic Survival Prediction Dataset

**Target Variable:**
- Survived

**Features Used:**
- Passenger Class (Pclass)
- Age
- Fare
- Number of Siblings/Spouses (SibSp)
- Number of Parents/Children (Parch)
- Gender (IsFemale)

---

## 🛠️ Section 0: Imports & Setup

Imported the required Python libraries for data preprocessing, model training, visualization, and evaluation.

### Libraries Used

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- DecisionTreeClassifier
- train_test_split
- accuracy_score
- classification_report
- confusion_matrix
- ConfusionMatrixDisplay
- plot_tree

---

## 📊 Section 1: Load Data & Preprocessing

Prepared the Titanic dataset before training the model.

### Data Preprocessing Steps

### ✅ Handling Missing Values

- Filled missing values in the Age column using the median.
- Filled missing values in the Embarked column using the mode.

### ✅ Encoding Categorical Features

- Converted the Sex column into numerical values.
- Male → 0
- Female → 1
- Created a new feature named IsFemale.

### ✅ Feature Selection

Selected the following input features:

- Pclass
- Age
- Fare
- SibSp
- Parch
- IsFemale

**Target Variable:**
- Survived

### ✅ Train-Test Split

- 80% Training Data
- 20% Testing Data

The dataset was divided into training and testing sets to evaluate the model on unseen data.

---

## 🌳 Section 2: How Decision Trees Split Data

Decision Trees recursively divide the dataset into smaller subsets based on feature values to make predictions. The algorithm selects the split that produces the purest child nodes.

### Gini Impurity

Gini Impurity measures how mixed the classes are within a node.

### Formula

\[
Gini = 1 - \sum_{i=1}^{n} p_i^2
\]

Where \(p_i\) represents the proportion of samples belonging to a particular class.

### Interpretation

| Gini Value | Meaning |
|---|---|
| **0** | Pure node – all samples belong to one class |
| **0.5** | Maximum impurity for a binary classification node |

The Decision Tree selects the split that reduces impurity the most.

---

## 🌲 Section 3: Training a Decision Tree Classifier

An unconstrained Decision Tree was trained using Scikit-learn.

```python
DecisionTreeClassifier(random_state=42)
```

No restrictions were placed on the maximum tree depth.

### Model Evaluation

The model was evaluated using:

- Training Accuracy
- Testing Accuracy
- Tree Depth
- Number of Leaf Nodes

### Observation

- The tree grew without a depth restriction.
- The model learned patterns from the training data.
- The tree structure was examined to understand its complexity.

---

## 🌿 Section 4: Decision Tree Visualization

Created a shallow Decision Tree using `max_depth=3` and visualized its structure using `plot_tree()`.

### Visualization Displays

- Split feature
- Gini impurity
- Number of samples
- Predicted class
- Class distribution

### Benefits

- Easy to understand and interpret.
- Shows the decision-making process.
- Helps understand how features influence predictions.
- Makes the tree structure visually clear.

---

## 📈 Key Learnings

- Decision Trees are supervised machine learning algorithms.
- They can be used for classification and regression.
- Decision Trees split data recursively.
- Gini Impurity helps determine the quality of a split.
- Decision Trees are easy to visualize and interpret.
- Scikit-learn can be used to train Decision Tree classifiers.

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

- Decision Tree Classification
- Gini Impurity
- Data Preprocessing
- Tree Visualization
- Model Training
- Model Evaluation

---

## ✅ Conclusion

Day 15 focused on the fundamentals and implementation of Decision Trees using the Titanic Survival Prediction dataset. I learned about data preprocessing, Gini Impurity, model training, and tree visualization, building a foundation for understanding model complexity and optimization.
