# B141 Data Mining: Customer Value, Churn and Product Affinity

Individual project for B141 Data Mining. Dataset: **Online Retail II**, UCI Machine Learning Repository ([https\://archive.ics.uci.edu/dataset/502/online+retail+ii](https://archive.ics.uci.edu/dataset/502/online+retail+ii), CC BY 4.0). Real transactions of a UK online gift-ware retailer, 01 Dec 2009 to 09 Dec 2011\.

## Questions answered

1. **Segmentation:** RFM features \+ K-Means, compared with Ward clustering and a Gaussian Mixture.  
2. **Churn prediction:** which active customers make no purchase in the next six months (logistic regression, random forest, gradient boosting vs. a majority baseline).  
3. **Market basket analysis:** FP-Growth \+ association rules (support, confidence, lift).  
4. **Recommender system:** collaborative filtering on purchases (popularity baseline, user-based CF, item-based CF with cosine and Jaccard similarity), tested on purchases after the churn cutoff.
5. **Module topics:** similarity and distances (robustness of the clustering), outlier detection (IQR, Isolation Forest, LOF), text mining (bag of words, TF-IDF and bigrams on product descriptions), graph mining (co-purchase network, communities, PageRank) and an Apriori check of the FP-Growth result.

## Repository

| Path | Content |
| :---- | :---- |
| `B141_Data_Mining.ipynb` | Full pipeline with outputs (objective, cleaning, EDA, mining tasks, evaluation) |
| `figures/` | Figures produced by the notebook (the report uses 9 of the 11 files) |
| `requirements.txt` | Python packages |
| `data/` | Created by the notebook (downloaded from UCI on first run; not committed) |

## Reproduce

```sh
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace B141_Data_Mining.ipynb
```

The first run downloads the dataset (about 45 MB) from the UCI URL above. Random seed is fixed (42). Runtime is about 3 minutes. The package versions in `requirements.txt` are the ones the notebook was last run with (Python 3.13).

## Key design decisions

- Cancellations, non-positive price/quantity, duplicates and non-product codes (POST, M, DOT, BANK CHARGES ...) are removed; reasons are shown with counts in the notebook.  
- Churn uses a **time-based cutoff (2011-06-09)**: features come only from before the cutoff, the label from the six months after, so there is no leakage.  
- The test set is used once, after tuning on the training set with cross-validation.
