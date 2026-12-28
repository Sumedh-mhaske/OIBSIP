# Customer Segmentation Analysis

RFM analysis and K-Means clustering on the UCI Online Retail dataset.

**Tech:** Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter

**Steps:** cleaning, RFM features, log transform and scaling, Elbow Method, K-Means, profiling.

**Run:** place the dataset in this folder and run all cells in the notebook.

## Insights

- **Cluster 0, Loyal high-value**: 713 customers, 64.9% of revenue, last purchase 12 days ago, 13.8 orders, spend 8088. Action: VIP rewards, early access, referral programme.
- **Cluster 1, Inactive low-value**: 1622 customers, 6.2% of revenue, last purchase 182 days ago, 1.3 orders, spend 341. Action: Low-cost reactivation email; limit ad spend.
- **Cluster 2, New or low-spend active**: 837 customers, 5.2% of revenue, last purchase 18 days ago, 2.2 orders, spend 557. Action: Onboarding emails, bundles, cross-selling.
- **Cluster 3, At-risk valuable**: 1166 customers, 23.6% of revenue, last purchase 72 days ago, 4.1 orders, spend 1802. Action: Personalised win-back campaign with a time-limited offer.

## Graphs

### Elbow Method

![Elbow Method](outputs/elbow.png)

### Recency vs Monetary

![Recency vs Monetary](outputs/scatter_Recency_Monetary.png)

### Frequency vs Monetary

![Frequency vs Monetary](outputs/scatter_Frequency_Monetary.png)

### Recency vs Frequency

![Recency vs Frequency](outputs/scatter_Recency_Frequency.png)

### Customers per Cluster

![Customers per Cluster](outputs/cluster_counts.png)
