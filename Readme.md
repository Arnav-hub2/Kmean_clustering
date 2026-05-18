# K-Means Student Performance Clustering

## 📌 Project Overview

This project uses the **K-Means Clustering Algorithm** to analyze student academic performance and group students into meaningful categories:

* 🏆 Topper Students
* 📘 Average Students
* ⚠️ Risk Students

The project is implemented using Python in a Jupyter Notebook (`.ipynb`) file.

---

# 🎯 Objective

The main objective of this project is to:

* Analyze student performance data
* Identify patterns among students
* Group similar students together using unsupervised learning
* Detect students who are performing well and students who may need support

---

# 🧠 Machine Learning Concept Used

## K-Means Clustering

K-Means is an **Unsupervised Machine Learning Algorithm** used to divide data into clusters based on similarity.

In this project:

* Students with similar academic behavior are grouped together
* The algorithm automatically forms clusters
* Each cluster represents a student performance category

---

# 📂 Dataset Information

The dataset contains student-related academic features such as:

* Study time
* Failures
* Absences
* Grades (G1, G2, G3)
* Free time
* Health
* Alcohol consumption
* Family relationship

Only numerical features are used for clustering.

---

# ⚙️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

# 🔄 Project Workflow

## 1. Data Loading

The student dataset is loaded using Pandas.

```python
import pandas as pd

df = pd.read_csv('student_data.csv')
```

---

## 2. Feature Selection

Only numeric columns are selected for clustering.

```python
numeric_cols = df.select_dtypes(include=['int64', 'float64']).columns
```

---

## 3. Outlier Checking

Outlier analysis was already performed before clustering.

Data distributions are visualized using histograms.

---

## 4. Feature Scaling

Standardization is applied because K-Means is distance-based.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
scaled_data = scaler.fit_transform(cluster_data)
```

---

## 5. Elbow Method

The Elbow Method is used to determine the optimal number of clusters.

```python
from sklearn.cluster import KMeans

wcss = []

for k in range(1,11):
    kmeans = KMeans(n_clusters=k)
    kmeans.fit(scaled_data)
    wcss.append(kmeans.inertia_)
```

The graph shows an elbow around **K = 3**, so 3 clusters are selected.

---

## 6. Applying K-Means Clustering

```python
kmeans = KMeans(n_clusters=3, random_state=42)
clusters = kmeans.fit_predict(scaled_data)
```

The model divides students into 3 clusters.

---

## 7. Cluster Interpretation

Clusters are interpreted using average final grades (`G3`).

### Cluster Categories

| Cluster Type        | Description                   |
| ------------------- | ----------------------------- |
| 🏆 Topper Students  | Highest academic performance  |
| 📘 Average Students | Moderate academic performance |
| ⚠️ Risk Students    | Lowest academic performance   |

---

# 📊 Visualization

PCA (Principal Component Analysis) is used to reduce dimensions and visualize clusters in 2D.

```python
from sklearn.decomposition import PCA
```

Scatter plots help visualize student groups clearly.

---

# ✅ Output

The final output includes:

* Clustered student dataset
* Student categories
* Visual cluster representation
* Cluster justification

The processed dataset is exported as:

```bash
clustered_student_data.csv
```

---

# 📈 Advantages of This Project

* Helps identify weak students early
* Assists teachers in monitoring performance
* Enables personalized academic support
* Improves student performance analysis

---

# 🚀 Future Improvements

Possible enhancements:

* Add real-time dashboard
* Use advanced clustering algorithms
* Build prediction models
* Add automatic report generation
* Deploy as a web application

---

# 📌 Conclusion

This project demonstrates how **K-Means Clustering** can be used in education analytics to classify students based on academic behavior and performance.

Using machine learning techniques, institutions can better understand student performance patterns and provide targeted support.

---

# 👨‍💻 Author

Student Performance Clustering Project using Machine Learning
