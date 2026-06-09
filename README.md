# ABCDEats — Customer Segmentation

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/) [![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

Customer segmentation project for **ABCDEats Inc.**, a fictional food delivery platform, developed as a Data Mining group project at NOVA IMS (2024/2025) following the **CRISP-DM** methodology.

Best solution: **Hierarchical Clustering (Ward)** merged across two perspectives — **4 final customer segments** characterised by cuisine preferences, spending behaviour, and ordering patterns.

---

## Business Context

ABCDEats collected three months of order data across three cities (~31,700 customers). The goal was to develop a data-driven segmentation strategy to support targeted marketing, reduce churn, and improve customer lifetime value.

**Business objectives:**

- Identify distinct customer groups based on behavioural and demographic patterns
- Develop actionable marketing strategies per segment
- Understand one-time customers separately to avoid bias in the core segmentation

---

## Approach

### 1. EDA — [`Notebook 1-EDA.ipynb`](Notebook%201-EDA.ipynb)

- Dataset of ~31,700 customers across 3 regions with 50+ features (demographics, order timing, cuisine spend, payment methods, promotions)
- Identified missing values in `customer_age`, `first_order`, and `HR_0`; distributions, correlations, and regional patterns explored
- Key finding: **22% of customers (6,908) made only one purchase** — separated for dedicated analysis to avoid bias

### 2. Data Preparation Part 1 — [`Notebook 2-Data Preparation_Part1.ipynb`](Notebook%202-Data%20Preparation_Part1.ipynb)

- Missing value imputation: `customer_age` → mean; `first_order` → 0 (same-day as `last_order`); `HR_0` → discrepancy correction
- Coherence checks across DOW and HR features
- Feature engineering for visualisation: cuisine aggregations (Asian, Western, Healthy, Street Food/Snacks, Desserts & Beverages, Other); time-of-day buckets (midday, evening, late night)

### 3. One-Time Customers — [`Notebook 3-One time customers.ipynb`](Notebook%203-One%20time%20customers.ipynb)

- Dedicated analysis of the 6,908 single-purchase customers (22% of data)
- Average spend: **€14.18** per order; top cuisine: **Asian** (4,000+ orders)
- Over 35% used a **delivery promotion** — key lever for reactivation campaigns
- Separated from the core dataset to avoid skewing outlier treatment and clustering

### 4. Data Preparation Part 2 — [`Notebook 4- Data Preparation_Part2.ipynb`](Notebook%204-%20Data%20Preparation_Part2.ipynb)

- Outlier treatment on the remaining 24,829 customers (78%) using IQR
- Feature engineering: `total_spent`, `avg_spent_per_order`, `customer_lifetime`, `avg_days_between_orders`, cuisine and time-of-day aggregations
- Feature reduction and RobustScaler transformation (chosen for skewed distributions)

### 5. Modelling — [`Notebook 5- Modeling.ipynb`](Notebook%205-%20Modeling.ipynb)

Three clustering algorithms tested across two independent perspectives:

**Perspectives:**
- **Customer Preference Profile** — cuisine spend, food diversity, time-of-day patterns
- **Customer Value Profile** — total spent, order frequency, vendor diversity, lifetime

**Algorithms & scoring (Silhouette, R², Calinski-Harabasz):**

| Algorithm | Perspective | R² | Calinski-Harabasz | Silhouette |
|---|---|---|---|---|
| K-Means | Preferences | 0.292 | 5845.8 | 0.388 |
| K-Means | Customer Value | 0.479 | 9736.9 | 0.327 |
| Mean-Shift | Preferences | 0.364 | 4046.0 | 0.386 |
| Mean-Shift | Customer Value | 0.056 | 1263.4 | 0.474 |
| **Hierarchical (Ward)** | **Preferences** | **0.454** | **5866.7** | **0.267** |
| **Hierarchical (Ward)** | **Customer Value** | **0.526** | **7825.9** | **0.225** |

**Selected:** Hierarchical Clustering (Ward linkage) for both perspectives — highest R² across both, best balance of metrics.

### 6. Evaluation — [`Notebook 6-Evaluation.ipynb`](Notebook%206-Evaluation.ipynb)

- Two-stage merge: manual (business logic) + Hierarchical clustering
- t-SNE visualisation of final clusters
- Feature importance via R² and Decision Tree
- **4 final segments** characterised across cuisine, time, region, and spending

---

## Results — Customer Segments

| Segment | Persona | Profile |
|---|---|---|
| **Cluster 0** | *Stephanie, the Explorer* | Highest total orders & spend · Western + Asian · Evening orders · Most diverse vendor base · Highest customer lifetime |
| **Cluster 1** | *The Health Niche* | Only segment buying Healthy cuisine · Second highest spend · Even time-of-day distribution · Slightly lower lifetime |
| **Cluster 2** | *The Night Owl* | Lowest total spend · Late-night only · Low food diversity · Lowest customer lifetime · High avg days between orders |
| **Cluster 3** | *The Street Food Regular* | Street Food/Snacks specialist · Highest avg spend per order · Late-night weekday pattern · Region 8000 concentrated |

---

## Repository Structure

```
├── Notebook 1-EDA.ipynb                        # Data understanding & exploration
├── Notebook 2-Data Preparation_Part1.ipynb     # Missing values, coherence, initial feature engineering
├── Notebook 3-One time customers.ipynb         # Dedicated one-time customer analysis
├── Notebook 4- Data Preparation_Part2.ipynb    # Outlier treatment, feature engineering, scaling
├── Notebook 5- Modeling.ipynb                  # K-Means, Mean-Shift, Hierarchical Clustering
├── Notebook 6-Evaluation.ipynb                 # Perspective merging, t-SNE, segment profiling
├── figures/                                    # Generated plots and visualisations
├── requirements.txt
├── .gitignore
└── README.md
```

> **Note:** The dataset (`ABCDEats_Dataset.csv`) is not included as it was provided privately for the course.

---

## Setup

```bash
pip install -r requirements.txt
```

Run notebooks in order (01 → 06).

---

## Tech Stack

`Python` · `scikit-learn` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `SciPy` · `CRISP-DM`

---

## Team

Group — Data Mining, NOVA IMS (2024/2025)

**Guilherme Godinho** · Maria Inês Assunção · Osmáiny Raimundo · Vinicius Lallo

---

## Author

**Guilherme Godinho** MSc Data Science and Advanced Analytics — NOVA IMS, Lisboa

[![LinkedIn](https://img.shields.io/badge/LinkedIn-guilherme--godinho-0077B5?logo=linkedin)](https://www.linkedin.com/in/guilherme-godinho-2493a6239/) [![Email](https://img.shields.io/badge/Email-guilhermefloresgodinho%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:guilhermefloresgodinho@gmail.com)
