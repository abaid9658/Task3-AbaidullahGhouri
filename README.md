# Project 3 — Unsupervised Learning: Customer Segmentation

**DecodeLabs Industrial Training Kit | Batch 2026**

## Overview

A complete unsupervised learning pipeline that discovers hidden mathematical groupings in unlabeled e-commerce customer data, then translates those groupings into actionable business personas. Built around the core principle of this track: **Discovering Hidden Value** through distance-based clustering, dimensionality reduction, and statistically justified — not guessed — cluster counts.

## Dataset

| Property | Value |
|---|---|
| Source | E-commerce orders dataset (same data as Project 1) |
| Raw rows | 1,200 orders |
| Aggregated to | 1,189 unique customers |
| File | `Dataset_for_Data_Analytics__1_.xlsx` |

Order-level data is aggregated to **one row per customer** (RFM-style: Recency, Frequency, Monetary) plus behavioral and categorical preference features, since K-Means requires one row per entity being clustered.

> **Honest caveat:** Only 11 of 1,189 customers placed more than one order, so "Frequency" carries limited signal here. Clusters in this run separate mainly on **spend, basket behavior, and channel/payment preference** rather than loyalty-over-time. A dataset with genuine repeat-purchase history would produce sharper, more loyalty-driven personas.

## Pipeline Architecture

```
Order-Level Data (1,200 orders)
        ↓
Groupby Aggregation → Customer-Level Features (20+ dimensions)
        ↓
StandardScaler (Phase 1: Fix Scale Distortion)
        ↓
PCA → 2 Principal Components (Phase 2: Curse of Dimensionality)
        ↓
Elbow Method + Silhouette Score → Optimal K (Phase 3: Mathematical Proof)
        ↓
K-Means Clustering → Business Personas (Phase 4: Actionable Insight)
```

## Key Engineering Decisions

### Phase 1 — The Scale Distortion Problem
K-Means relies on Euclidean distance:

$$d(p, q) = \sqrt{\sum_{i=1}^{n} (q_i - p_i)^2}$$

`Total_Spend` (hundreds–thousands of dollars) would otherwise dominate `Cart_Utilization` (range 0–1) completely. `StandardScaler` normalizes every feature to μ=0, σ=1, giving each one equal mathematical voting power.

### Phase 2 — The Curse of Dimensionality
Over 20 features (RFM metrics + one-hot encoded product/payment/referral preferences) make raw distance metrics unreliable — points become increasingly equidistant in high-dimensional space.

**PCA** projects this cloud onto 2 orthogonal Principal Components that capture the maximum possible variance, like finding the best angle to cast a shadow of a high-dimensional object.

### Phase 3 — Mathematical Proof of Clusters
Two methods are combined to choose K rather than guessing:

| Method | Formula | What It Shows |
|---|---|---|
| Elbow Method (WCSS) | $\sum_{j=1}^{K}\sum_{i \in C_j} \lVert x_i - \mu_j \rVert^2$ | Point of diminishing returns as K increases |
| Silhouette Score | $\dfrac{b(i) - a(i)}{\max(a(i), b(i))}$ | Cluster cohesion vs. separation, range -1 to +1 |

K=2 through K=10 are tested; the final K is chosen using both the elbow bend and the silhouette peak.

### Phase 4 — Business Personas
Clusters are translated into human-readable personas using **rule-based logic grounded in each cluster's actual mean profile** (spend rank, recency rank, coupon usage rate) — not assumption:

- 💎 **High-Value Loyalists** — high spend, recent activity, premium behavior
- ⚠️ **At-Risk Casuals** — longest gap since last purchase, re-engagement target
- 🏷️ **Bargain Hunters** — high coupon usage, price-sensitive
- 🛒 **Steady Mainstream Buyers** — moderate spend and engagement

## Files in This Project

| File | Description |
|---|---|
| `DS_Project3_Customer_Segmentation.ipynb` | Full notebook — feature engineering, PCA, Elbow/Silhouette, K-Means, personas |
| `Dataset_for_Data_Analytics__1_.xlsx` | Raw order-level dataset (must sit in the same folder as the notebook) |
| `Customer_Segments_Final.csv` | Output — every customer tagged with `Cluster` and `Persona` |
| `README.md` | This file |

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

Open the notebook and run all cells top to bottom. This dataset is small (1,189 customers, 2D PCA space) — the entire notebook executes in well under a minute.

## Core Mandates Checklist

- [x] Continuous scales standardized before clustering
- [x] High-dimensional space (20+ features) compressed via PCA
- [x] Cluster count (K) validated mathematically — Elbow + Silhouette, not guesswork
- [x] Statistical clusters translated into human business personas
- [x] Final segmented dataset exported as a deliverable

---
**DecodeLabs | Batch 2026**
