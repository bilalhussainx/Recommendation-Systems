# Recommendation Systems: Amazon electronics ratings

Data science coursework that builds product recommenders from Amazon electronics ratings (`user_id`, `prod_id`, `rating`).

## Contents

`Collab` is a plain-text export of a Google Colab notebook: the assignment text, code cells, written observations and some cell outputs. It is not an `.ipynb` file.

## What the code covers

- Filtering to users with at least 50 ratings and products with at least 5, then exploratory analysis
- Rank-based recommendations from average rating and rating count
- User-user and item-item collaborative filtering (`KNNBasic`, scikit-surprise)
- Matrix factorization (`SVD`)
- Grid search over hyperparameters, evaluated with RMSE and precision, recall and F1 at k=10

## Stack

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-surprise, Google Colab.

## Results saved in the export

| Model | Metric | Value |
|---|---|---|
| User-user KNN, cosine, baseline (test split) | RMSE | 1.026 |
| | Precision@10 | 0.844 |
| | Recall@10 | 0.862 |
| | F1 | 0.853 |
| User-user KNN grid search (3-fold CV) | Best RMSE | 0.971 |

Outputs for the other models are not saved, so the written comparisons between them cannot be checked from this repository.

## How to run

The dataset (`ratings_Electronics.csv`) is not included.

1. Create a notebook in Google Colab and copy the code cells from `Collab` into it, skipping the printed output and prose. Some lines are repeated or collapsed onto one line by the export.
2. Install `numpy==1.26.4` and restart the runtime, then `pip install scikit-surprise`.
3. Upload `ratings_Electronics.csv` when prompted and run the cells in order.

## Status

Finished coursework, kept for reference. Not maintained.
