# AI304 Unsupervised Learning Lab — Assignment II
## Consumer Purchase Behaviour Pattern Discovery

**B.Tech VI Semester | AIML | Submission Due: 05/03/2026**
---

## Overview

This project applies unsupervised machine learning techniques to discover customer purchase behaviour patterns in the Online Retail dataset (UCI). It involves market basket analysis using association rule mining and customer segmentation using RFM-based K-Means clustering.

---

## Dataset

- **Source:** UCI Machine Learning Repository  
- **URL:** https://archive.ics.uci.edu/ml/datasets/online+retail  
- **File:** `Online Retail.csv`  
- **Description:** Transactional data from a UK-based online retailer (2010–2011), containing ~541,909 rows and 8 columns.

Download the dataset manually and place `Online Retail.csv` in the root project directory before running any notebooks.

---

## Project Structure
```
├── Online Retail.csv              
├── notebook_01_preprocessing.ipynb
├── notebook_02_feature_engineering.ipynb
├── notebook_03_modelling.ipynb
├── notebook_04_visualization.ipynb
├── notebook_05_interpretation.ipynb
├── README.md
├── presentation.ppt               
└── outputs/                        
    ├── online_retail_clean.csv
    ├── rfm_table.csv
    ├── rfm_scaled.csv
    ├── rfm_clustered.csv
    ├── association_rules.csv
    └── *.png                       
```

---

## Execution Order

> **Run notebooks strictly in this order.** Each notebook saves intermediate files used by the next.

| Order | Notebook | Input | Output |
|-------|----------|-------|--------|
| 1 | `notebook_01_preprocessing.ipynb` | `Online Retail.xlsx` | `online_retail_clean.csv` |
| 2 | `notebook_02_feature_engineering.ipynb` | `online_retail_clean.csv` | `rfm_table.csv`, `rfm_scaled.csv` |
| 3 | `notebook_03_modelling.ipynb` | `rfm_scaled.csv`, `online_retail_clean.csv` | `rfm_clustered.csv`, `association_rules.csv` |
| 4 | `notebook_04_visualization.ipynb` | `rfm_clustered.csv`, `association_rules.csv` | Plots (`.png`) |
| 5 | `notebook_05_interpretation.ipynb` | `rfm_clustered.csv`, `association_rules.csv` | Business + ethics report |

---

## Software Environment

| Component | Version |
|-----------|---------|
| Python | 3.10.x |
| Jupyter Notebook | 6.5.x or JupyterLab 3.x |
| pandas | 1.5.x |
| numpy | 1.23.x |
| scikit-learn | 1.2.x |
| mlxtend | 0.21.x |
| matplotlib | 3.6.x |
| seaborn | 0.12.x |
| openpyxl | 3.0.x |

---

## Installation
```bash
pip install pandas numpy scikit-learn mlxtend matplotlib seaborn openpyxl jupyterlab
```


---

## Models Used

### 1. RFM Feature Engineering
Constructs three customer-level metrics:
- **Recency** — Days since last purchase
- **Frequency** — Number of unique invoices
- **Monetary** — Total spend

### 2. Apriori Algorithm (Association Rule Mining)
- Library: `mlxtend`
- Discovers frequent itemsets with `min_support=0.03`
- Generates rules filtered by `lift > 1.0`

### 3. K-Means Clustering
- Library: `sklearn.cluster.KMeans`
- Optimal k determined by Elbow Method + Silhouette Score
- Clusters customers into distinct behavioural segments

---

## Key Results

- **4 customer segments** identified: High-Value Loyals, At-Risk Customers, New/Recent Buyers, Occasional Buyers
- **Top association rules** reveal strongly co-purchased product pairs useful for bundling and recommendation
- **High-Value Loyals** contribute the majority of total revenue despite being a minority of customers

---

## Ethical Considerations

- Customer data is used only for academic analysis; no personally identifiable information is exposed
- Segmentation should not be used to discriminate or exclude customers based on socioeconomic proxies
- All clustering is descriptive, not prescriptive — human judgment is required before acting on insights

---

## Authors

**Group Members:**
    **-Sakshi BTECH/10319/23**
    **-Anjali Anand BTECH/10089/23**
    **-Satyam Kumar BTECH/10355/23**
    **-Mayank Kumar BTECH/10438/23**
  