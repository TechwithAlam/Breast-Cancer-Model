# 🧠 Breast Cancer ML Model

## Supervised vs Unsupervised Learning

---

## 📌 Overview

This project compares **supervised learning** and **unsupervised learning** using a real-world medical dataset.
It demonstrates how different machine learning approaches can be applied to the same data.

---

## 🎯 Objective

* Build a classification model using supervised learning
* Apply clustering using unsupervised learning
* Compare their performance and behavior

---

## 📊 Dataset

* Breast Cancer dataset
* Features: tumor characteristics (radius, texture, etc.)
* Target:

  * 0 → Malignant (cancerous)
  * 1 → Benign (non-cancerous)

---

## ⚙️ Methods

### 🔹 Supervised Learning

* Algorithm: Logistic Regression
* Task: Classification
* Metrics used:

  * Accuracy
  * Precision
  * Recall
  * F1 Score
  * Confusion Matrix

---

### 🔹 Unsupervised Learning

* Algorithm: K-Means Clustering
* Task: Group similar data points
* Evaluation:

  * Cluster accuracy (compared with labels)
  * Silhouette Score

---

## 📈 Results

### ✔ Supervised Model

* Accuracy: ~95%
* High precision and recall
* Reliable classification performance

### ✔ Unsupervised Model

* K-Means accuracy: ~85–95%
* Silhouette score indicates clustering quality

---

## 📊 Visualization

* Scatter plot showing clusters based on selected features

---

## 🧠 Key Insights

* Supervised learning gives accurate predictions using labeled data
* Unsupervised learning finds hidden patterns without labels
* Logistic Regression performs better for classification tasks
* K-Means provides useful grouping but is less reliable than supervised models

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

---

## 📌 Author

**Md Kamreaj Alam**
B.Tech Computer Science (AI)
