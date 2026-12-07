# E-Commerce Delivery Delay Prediction

Group project: predicting delivery_delay_days (a continuous target) with
Linear Regression, SVR (RBF), Random Forest and XGBoost.

Members: Nagaraju Gorantla, Aman Shah, Hima Tejaswini Korada

## Dataset
E-Commerce Delivery Analytics Dataset (datascikhan, 2026), Kaggle:
https://www.kaggle.com/datasets/datascikhan/e-commerce-delivery-and-shipping-data-2026
The data is not included in this repository. Download it from the link above.

## How to run (Google Colab)
1. Go to https://colab.research.google.com and choose File > Upload notebook.
   Select E_commerce_Delivery_Delay.ipynb.
2. Click the folder icon in the left sidebar and upload the downloaded dataset
   so it is saved as /content/E-commerce_Delivery_Shipping_Data_2026.csv
3. Choose Runtime > Run all. The full run takes about 20 minutes
   (the SVR model is the slowest part). A fixed random seed (42) makes
   the results repeatable.

To run on your own computer instead: run `pip install -r requirements.txt`,
open the notebook in Jupyter, and change the path in the read_csv line to
just the file name.

## What the notebook does
Leakage removal, EDA, feature engineering, 5-fold cross-validation of four
models, RFE, randomized hyperparameter tuning, permutation importance, residual
and subgroup error analysis. Charts are in /figures and the result tables are
in /figures as CSV files.
