# Customer Segmentation and Retention Analytics

## Problem Description

Retail and e-commerce businesses often treat their entire customer base uniformly, leading to inefficient marketing spend and undetected customer churn. Raw transactional logs are noisy—containing missing customer identifiers, duplicate rows, cancelled orders, and zero-price entries—while customer purchase frequency and monetary spend are heavily skewed by a small group of high-volume buyers. Without behavioral segmentation and longitudinal retention tracking, businesses lack visibility into which customers drive the majority of revenue, which previously active accounts are at risk of churning, and how customer retention decays after initial acquisition.

## Proposed Solution

This project implements an end-to-end customer analytics pipeline on the Online Retail II transactional dataset (`1,067,371` raw records across `25` months):

1. **Data Cleaning & Preparation:** Removes records with missing `Customer ID` (`243,007`), exact duplicates (`26,479`), negative-quantity cancellations (`18,390`), and zero-price anomalies (`70`), retaining `779,425` valid transactions across `5,878` unique customers and computing line-item `Revenue` (`Quantity × Price`).
2. **RFM Behavioral Feature Engineering:** Aggregates customer-level **Recency** (days since last purchase), **Frequency** (unique invoices), and **Monetary** (total spend), then applies `log1p` transformation and `StandardScaler` standardization to normalize heavily skewed distributions (`Monetary` skewness reduced from `25.07` to `0.27`).
3. **K-Means Customer Segmentation:** Evaluates `K = 2..10` using the Elbow method and Silhouette scores, selecting `K = 5` to group customers into five actionable segments: **Champions** (`7.79%` of customers, `54.88%` of revenue), **Loyal Customers** (`22.01%`), **At-Risk Customers** (`23.19%`), **New / Developing Customers** (`19.45%`), and **Dormant Customers** (`27.56%`).
4. **Cohort & Retention Analysis:** Groups customers by acquisition month (`2009-12` to `2011-12`) and tracks monthly repeat purchase retention across `25` cohorts (`325` cohort-period observations).
5. **SQL Business Analysis & Tableau Dashboard:** Executes `9` analytical MySQL queries to quantify segment KPIs, top high-value customers, and revenue at risk (`1.89M` in At-Risk customers), and visualizes all segment and retention metrics in a `6`-view interactive Tableau dashboard.

## Tech Stack

* **Python** (Data processing, feature engineering, and modeling)
* **Pandas & NumPy** (Data cleaning, RFM aggregation, cohort pivoting, `log1p` transformation)
* **Scikit-learn** (`StandardScaler`, `KMeans`, `silhouette_score`)
* **Matplotlib** (Elbow curve and cohort retention heatmap visualization)
* **Jupyter Notebook** (Interactive analysis workflow)
* **SQL / MySQL** (Segment KPI and revenue-at-risk querying)
* **Tableau** (Interactive executive dashboarding)
