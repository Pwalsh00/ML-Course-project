Photovoltaic (Solar) Power Prediction on Large-Scale Spatiotemporal Data
Machine Learning Course Project
Project Overview
This project investigates machine learning methods for photovoltaic (PV) power forecasting and sky-condition classification using meteorological and irradiance measurements from multiple U.S. cities.
The project explores five machine learning paradigms:
Supervised Classification
Supervised Regression
Dimension Reduction
Semi-Supervised Learning
Transfer Learning
The dataset contains irradiance, weather, cloud, and photovoltaic output measurements collected from multiple solar sites.


Dataset: datasets/Further Consolidated Data, HnL.xlsx

Running the Experiments
Problem 1 – Supervised Classification
Notebook(s): Sky-Classification-Model.ipynb
             Generation-Regime Classification-Model.ipynb
To run:
Open the notebook in Jupyter Notebook or VS Code.
Select the appropriate Python environment.
Run all cells from top to bottom.

Outputs:
Balanced Accuracy
Confusion Matrix
Classification Report
Cross-city classification results

Problem 2 – Supervised Regression
Notebook: Supervised Regression.ipynb
Outputs:
RMSE
MAE
nRMSE
Prediction vs. truth plots

Problem 3 – Dimension Reduction
Notebook: Dimension-Reduction.ipynb
Outputs:
PCA Explained Variance Curve
Variance Retained by PCA Components
t-SNE Visualization
Classification and Regression Performance Comparisons

Problem 4 – Semi-Supervised Learning
Notebook: SemiSupervised Learning
Outputs:
Label Efficiency Curves
Supervised vs. SSL Comparison
Cross-city SSL Results

Problem 5 – Transfer Learning
Notebook: Transfer Learning.ipynb
Outputs:
Zero-shot Results
Few-shot Results
Transfer Learning Results



Requirements:
    pip install pandas numpy matplotlib scikit-learn openpyxl
    pip install xgboost lightgbm catboost

Results Files:
    results/results.csv



