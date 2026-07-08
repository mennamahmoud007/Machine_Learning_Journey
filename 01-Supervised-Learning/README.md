# Supervised Learning — Student Grade Predictor

Notebook: `Student_Grade_Predictor.ipynb`

## Summary
- Data source: Kaggle dataset (student performance) loaded via script.
- Steps performed:
  - Load and inspect the data, check missing values and basic statistics.
  - Detect and handle outliers using IQR clipping for numeric features.
  - Exploratory Data Analysis (histograms, boxplots, correlation matrix). Key observations: `G1` and `G2` strongly correlate with final grade `G3`; absences and study time influence performance.
  - Feature engineering: created a `G3_class` bucket for quick analysis (Low / Medium / High).
  - Preprocessing: one-hot encoding for categorical variables, standard scaling for numeric features, train/val/test split.
  - Saved processed CSVs (`train.csv`, `val.csv`, `test.csv`) in this folder (`output/` also contains exported datasets).
  - Models trained and evaluated: Linear Regression, KNN Regressor, Decision Tree Regressor. Decision Tree gave the best MAE in this experiment.
  
## Skills Practiced

- Data Cleaning
- Feature Engineering
- Data Visualization
- Model Training
- Model Evaluation

## How to run
- Open `Student_Grade_Predictor.ipynb` and run the cells top-to-bottom.
- Required: `pandas`, `numpy`, `scikit-learn`, `seaborn`, `matplotlib`, `scipy`. See repository `requirements.txt`.

## Notes & next steps
- Try additional models (Random Forest, Gradient Boosting, simple neural networks).
- Explore more feature interactions and model hyperparameter tuning.
