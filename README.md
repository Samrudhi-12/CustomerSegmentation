# Customer Segmentation

**Samrudhi Katariya | Unsupervised Machine Learning | Business Analytics**

An end-to-end clustering study for understanding wholesale customers based on annual spending behaviour. The project compares unsupervised algorithms and translates patterns into testable business hypotheses, without claiming that clusters are definitive customer types.

## Business problem

A wholesale distributor serves customers with different product needs. Instead of relying on broad customer labels, can spending patterns reveal groups that might benefit from different product bundles or account services?

## Dataset

440 customers and six spend categories: fresh products, milk, groceries, frozen products, detergents/paper and delicatessen. Channel and Region are held aside from clustering for descriptive context. Source: Cardoso, M. (2013), *Wholesale customers*, UCI Machine Learning Repository, [DOI](https://doi.org/10.24432/C5030X), CC BY 4.0. [Provenance and dataset license](data/README.md).

## Methodology

1. Inspect missing values, schema, distributions and skewness.
2. Apply log1p and standard scaling to the six spending variables.
3. Compare K-Means and Ward hierarchical clustering for 2–8 clusters.
4. Evaluate silhouette, Davies–Bouldin and inertia; select using silhouette.
5. Examine a Ward dendrogram and PCA projection.
6. Check K-Means stability across 20 random 80% subsamples.
7. Interpret original-unit medians and relative spending; propose business experiments.

## Results

| Metric | Recorded result |
| --- | ---: |
| Selected clustering | K-Means, k = 2 |
| Silhouette | 0.290 |
| Davies–Bouldin | 1.352 |
| Median resampling ARI | 0.973 |
| PCA two-component variance | 71.27% |

The internal metrics favour two clusters in the evaluated configuration. Their separation is modest despite relatively stable resampling assignments; the groups should not be treated as guaranteed categories.

| Segment | Customers | Median total spend (m.u.) | Distinctive spending patterns | Suggested experiment |
| --- | ---: | ---: | --- | --- |
| 1 | 252 (57.3%) | 19,745 | Fresh and frozen relative to overall category medians | Test fresh/frozen bundles and delivery support |
| 2 | 188 (42.7%) | 35,222.5 | Detergents/paper, grocery and milk relative to overall category medians | Test category replenishment or volume bundles |

These are proposals for validation, not measured increases in revenue.

## Explore the project

[Open the executed notebook](Customer_Segmentation.ipynb) for code, charts and evaluation.

```text
Customer_Segmentation/
├── Customer_Segmentation.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md
│   └── wholesale_customers.csv
└── results/
    ├── model_comparison.csv
    ├── segment_profiles.csv
    ├── relative_spending.csv
    ├── customer_segments.csv
    ├── stability.csv
    └── summary.json
```

## Run locally

Open a terminal in the extracted project folder (where requirements.txt is located).

```powershell
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open the existing notebook and choose **Run > Run All Cells**. Prefer a project-specific virtual environment. Keep the data folder next to the notebook. No internet connection is needed after dependency installation. The notebook was executed using Python 3.12.16, scikit-learn 1.8.0, pandas 2.2.3, NumPy 2.3.5, Matplotlib 3.10.8 and Seaborn 0.13.2. Results can vary across versions.

## Limitations

The small, historical dataset does not establish performance on future customers. Cluster results depend on scaling, available spending variables and algorithm assumptions. No external labels or prospective campaign outcomes were used. Internal clustering scores and stability are diagnostic, not accuracy or evidence of sales impact.

## Technologies

Python, Pandas, NumPy, SciPy, Scikit-learn, Matplotlib, Seaborn and JupyterLab.
