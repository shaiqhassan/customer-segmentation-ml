# Customer Segmentation Using Unsupervised Machine Learning

## Project Overview
This project applies unsupervised machine learning techniques to segment customers based on demographic and behavioral attributes. Using clustering methods, the goal is to discover meaningful customer groups without predefined labels and interpret these segments from a business perspective.

---

## Problem Statement
Can customers be grouped into distinct segments based on age, income, and spending behavior to support targeted marketing and decision-making?

---

## Dataset
- Source: Mall Customer Segmentation Dataset
- Type: Structured, individual-level customer data
- Features:
  - Gender
  - Age
  - Annual Income
  - Spending Score

---

## Methodology
1. Data loading and inspection
2. Feature selection and encoding
3. Feature scaling using StandardScaler
4. Determination of optimal clusters using the Elbow Method
5. K-Means clustering
6. Cluster quality evaluation using Silhouette Score
7. Dimensionality reduction using PCA for visualization
8. Interpretation of customer segments

---

## Models & Techniques Used
- K-Means Clustering
- Elbow Method
- Silhouette Score
- Principal Component Analysis (PCA)

---

## Key Visualizations
- Elbow curve to determine optimal number of clusters
- 2D PCA projection of customer clusters

All visual outputs are saved in the `visuals/` directory.

---

## Project Structure
customer-segmentation-ml/
│
├── data/
│ └── customers.csv
│
├── notebooks/
│ └── analysis.ipynb
│
├── visuals/
│ ├── elbow_curve.png
│ └── clusters_2d.png
│
├── README.md
└── requirements.txt


---

## Skills Demonstrated
- Unsupervised machine learning
- Clustering and segmentation
- Feature scaling and preprocessing
- Model evaluation without labels
- Dimensionality reduction
- Data visualization and interpretation
- Reproducible project structuring

---

## Conclusion
This project demonstrates how unsupervised learning can be used to uncover hidden patterns in customer data. The resulting segments provide insights that can be used for targeted strategies, personalized marketing, and improved decision-making.

