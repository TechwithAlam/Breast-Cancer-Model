# 🧠 Breast Cancer ML Model

## Supervised vs Unsupervised Learning

---

## 📌 Overview

This project demonstrates the difference between **supervised learning** and **unsupervised learning** using a real-world medical dataset.

---

## 🎯 Objective

* Build a classification model using Logistic Regression
* Apply clustering using K-Means
* Compare performance and behavior of both approaches

---

## 📊 Dataset

* Breast Cancer dataset from scikit-learn
* Total samples: **569**
* Features: **30 numerical features**
* Target:

  * 0 → Malignant (cancerous)
  * 1 → Benign (non-cancerous)

---

## ⚙️ Methods

### 🔹 Supervised Learning (Classification)

* Algorithm: Logistic Regression
* Train-Test Split: 80/20

#### 📈 Results:

* Accuracy: **0.956**
* Precision: **0.946**
* Recall: **0.986**
* F1 Score: **0.966**

---

### 🔹 Unsupervised Learning (Clustering)

* Algorithm: K-Means (k=2)

#### 📈 Results:

* K-Means Accuracy: **0.854**
* Silhouette Score: **0.697**

---

## 📊 Visualization

* Scatter plot of clusters using selected features

---

## 🧠 Key Insights

* Supervised learning provides accurate predictions using labeled data
* Unsupervised learning identifies patterns without labels
* Logistic Regression performs better for classification tasks
* K-Means gives approximate grouping but is less reliable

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
