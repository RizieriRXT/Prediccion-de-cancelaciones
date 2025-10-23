# 🏋️‍♀️ Data-Driven Retention Strategy: Churn Prediction for Model Fitness

This project analyzes customer behavior at Model Fitness, a gym chain aiming to reduce client churn through data analytics. The goal is to predict which clients are likely to cancel their membership and to identify actionable strategies for retention.

---

## 🎯 Objective

To test the hypothesis:

> Customer churn can be predicted using behavioral, demographic, and contract-related features, and targeted strategies can reduce attrition.

---

## 🛠️ Technologies Used

- **Python**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, SciPy
- **Jupyter Notebook**: Interactive environment for analysis
- **CSV Dataset**: `/datasets/gym_churn_us.csv`

---

## 🔍 Key Steps

### 1. Exploratory Data Analysis (EDA)
- Assessed missing values, averages, and standard deviations using `describe()`.
- Compared feature distributions between churned and retained clients using `groupby()`.
- Visualized key features with histograms and bar plots.
- Generated a correlation matrix to identify influential variables.

### 2. Churn Prediction Modeling
- Built a binary classification model to predict churn.
- Split data into training and validation sets using `train_test_split()`.
- Trained two models:
  - Logistic Regression
  - Random Forest
- Evaluated both using accuracy, precision, and recall.
- Selected the best-performing model for deployment.

### 3. User Clustering
- Removed churn column and standardized features.
- Used hierarchical clustering (`linkage()`) and dendrogram to estimate cluster count.
- Applied K-Means clustering with `n=5`.
- Analyzed cluster profiles and feature distributions.
- Calculated churn rate per cluster to identify loyal vs. at-risk groups.

### 4. Strategic Recommendations
- Identified high-risk clusters with low engagement and short contract periods.
- Proposed retention strategies based on cluster traits and churn drivers.

---

## ✅ Results

- **Key churn indicators**: low visit frequency, short lifetime, no group participation, minimal additional spending.
- **Best model**: Random Forest with higher precision and recall.
- **Cluster insights**:
  - Cluster 2: High churn, low engagement → target with reactivation campaigns.
  - Cluster 4: Loyal clients with long contracts → reward with loyalty perks.

---

## 📚 Sources Consulted

1. **Scikit-learn Documentation** – Model training and evaluation.
2. **Pandas & NumPy Docs** – Data manipulation and statistical summaries.
3. **Seaborn Gallery** – Visualizing distributions and correlations.
4. **SciPy Clustering Guide** – Hierarchical clustering and dendrograms.
5. **Customer Retention Strategies (Harvard Business Review)** – Industry best practices.
6. **Churn Prediction in Fitness Industry (Kaggle)** – Benchmarks and modeling examples.
7. **Marketing Segmentation Techniques (HubSpot)** – Cluster-based targeting.
8. **Jupyter Notebook Tips (Real Python)** – Workflow optimization.
9. **Data Cleaning Techniques (Towards Data Science)** – Handling missing and noisy data.
10. **GitHub Markdown Guide** – Project documentation formatting.

---
