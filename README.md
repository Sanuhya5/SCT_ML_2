# 🛍️ Customer Segmentation using K-Means Clustering
### SkillCraft Technology — Machine Learning Internship | Task 2

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://python.org)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.x-orange?logo=scikit-learn)](https://scikit-learn.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](https://jupyter.org)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## 📌 Objective

Apply **K-Means Clustering** to segment mall customers into distinct groups based on their **Annual Income** and **Spending Score**, enabling targeted marketing strategies.

---

## 📂 Project Structure

```
SkillCraft_ML_Task2/
│
├── 📓 Customer_Segmentation_KMeans.ipynb   ← Main Jupyter Notebook
├── 📄 Mall_Customers.csv                   ← Raw dataset
├── 📄 Mall_Customers_Clustered.csv         ← Output: dataset with cluster labels
├── 📋 requirements.txt                     ← Python dependencies
├── 📖 README.md                            ← This file
│
└── 📊 plots/
    ├── 01_feature_distributions.png
    ├── 02_gender_analysis.png
    ├── 03_correlation_heatmap.png
    ├── 04_pairplot.png
    ├── 05_elbow_silhouette.png             ← Elbow Curve + Silhouette Score
    ├── 06_cluster_scatter.png             ← Main Cluster Scatter Plot ⭐
    ├── 07_cluster_centers.png
    ├── 08_cluster_boxplots.png
    ├── 09_3d_clusters.png                 ← 3D visualization (Income × Score × Age)
    └── 10_cluster_sizes.png
```

---

## 📊 Dataset

| Feature | Description |
|--------|-------------|
| `CustomerID` | Unique customer identifier |
| `Gender` | Male / Female |
| `Age` | Customer age in years |
| `Annual Income (k$)` | Annual income in thousands of USD |
| `Spending Score (1-100)` | Score assigned by mall (1 = low, 100 = high spending) |

**Source:** [Mall Customer Segmentation Data — Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)  
**Size:** 200 customers × 5 features

---

## 🧠 Concepts Covered

### What is Clustering?
Clustering is an **unsupervised ML** technique that groups similar data points without pre-labeled categories. It discovers hidden patterns and natural structures in data.

### What is K-Means?
K-Means partitions `n` observations into `k` clusters, assigning each point to the cluster with the **nearest centroid** (mean). It iteratively refines cluster assignments until convergence.

### What is the Elbow Method?
A heuristic to find the optimal `K` by plotting **WCSS (Within-Cluster Sum of Squares)** against K values. The "elbow" — where the rate of WCSS decrease sharply slows — indicates the best K.

### What are Centroids?
A centroid is the **geometric center (mean point)** of a cluster. It represents the "average" member of that group and is used to assign new points to clusters.

---

## 🚀 How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/SkillCraft_ML_Task2.git
cd SkillCraft_ML_Task2
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook Customer_Segmentation_KMeans.ipynb
```

### 4. Run All Cells
In Jupyter: **Kernel → Restart & Run All**

---

## 📈 Results

### Optimal K = 5 (via Elbow Method)

| Metric | Value |
|--------|-------|
| **Optimal Clusters (K)** | **5** |
| WCSS / Inertia | 21,629.68 |
| Silhouette Score | **0.6000** ✅ |
| Davies-Bouldin Index | 0.5205 (lower = better) |

> Silhouette Score of **0.60** indicates a **strong cluster structure**.

---

## 🎯 Customer Segments

| Cluster | Profile | Business Label | Recommended Strategy |
|---------|---------|---------------|----------------------|
| C1 | Low Income, High Spend | Impulsive Buyers | BNPL offers, Loyalty Rewards |
| C2 | High Income, Low Spend | Careful Savers | Premium products, Exclusive offers |
| C3 | Avg Income & Spend | Standard Customers | Membership programs, Retention |
| **C4** | **High Income, High Spend** | **⭐ Target Customers** | **VIP programs, New Launches** |
| C5 | Low Income, Low Spend | Budget Shoppers | Discounts, Flash Sales |

---

## 📊 Key Visualizations

| Plot | Description |
|------|-------------|
| `05_elbow_silhouette.png` | Elbow curve + Silhouette score — determines K=5 |
| `06_cluster_scatter.png` | Main segmentation scatter plot with centroids |
| `07_cluster_centers.png` | Bar charts showing centroid positions |
| `08_cluster_boxplots.png` | Distribution of features per cluster |
| `09_3d_clusters.png` | 3D plot using Income, Score, and Age |

---

## 🛠️ Tech Stack

- **Python 3.8+**
- **NumPy** — numerical operations
- **Pandas** — data manipulation
- **Scikit-Learn** — K-Means, evaluation metrics
- **Matplotlib** — plotting
- **Seaborn** — statistical visualizations

---

## 📝 Notebook Structure

1. 📚 Theory & Concepts (K-Means, Elbow Method, Centroids)
2. 📥 Import Libraries
3. 📊 Load Dataset
4. 🔍 Data Exploration & Cleaning
5. 📉 Exploratory Data Analysis (EDA)
6. ✅ Feature Selection
7. 📐 Elbow Method — Finding Optimal K
8. 🤖 Apply K-Means (K=5)
9. 📊 Cluster Visualizations (6 charts)
10. 📏 Evaluation Metrics
11. 💼 Business Segment Profiles
12. 💾 Export Clustered Dataset

---

## 🏢 Internship Details

| Field | Details |
|-------|---------|
| **Organization** | SkillCraft Technology |
| **Role** | Machine Learning Intern |
| **Task** | Task 2 — Customer Segmentation |
| **Author** | [Your Name] |
| **LinkedIn** | [Your LinkedIn] |
| **GitHub** | [Your GitHub] |

---

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

*Built with ❤️ as part of SkillCraft Technology ML Internship*
