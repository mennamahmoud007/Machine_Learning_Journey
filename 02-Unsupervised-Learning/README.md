# Unsupervised Learning — Wholesale Customer Clustering

Notebook: `Wholesale_Customer_Clustering.ipynb`

## Summary
- Data source: Wholesale customers dataset (Kaggle).
- Steps performed:
  - Load and inspect data, drop categorical columns (`Channel`, `Region`) for distance-based clustering.
  - Exploratory Data Analysis and visualization; noted skewness/outliers.
  - Preprocessing: `StandardScaler` to normalize features.
  - Dimensionality reduction with PCA (2D) for visualization.
  - Applied clustering algorithms: K-Means (with Elbow method), Hierarchical (agglomerative with dendrogram), and DBSCAN.
  - Evaluated clusters using Silhouette Score. DBSCAN removed noise and showed good silhouette in this run, but K-Means was highlighted for stability and interpretability.

## Skills Practiced

- PCA
- StandardScaler
- K-Means
- Hierarchical Clustering
- DBSCAN
- Silhouette Score

## How to run
- Open `Wholesale_Customer_Clustering.ipynb` and run cells.
- Required: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `scipy`.

## Notes & next steps
- Experiment with robust scaling, feature transforms (log), and cluster profiling to better interpret cluster segments.
