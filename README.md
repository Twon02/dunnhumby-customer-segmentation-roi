# Customer Segmentation & ROI Playbooks (dunnhumby – Complete Journey)

**Goal.** Segment U.S. grocery customers and translate segments into **actionable campaigns with modeled ROI**.  
**Stack.** Python (pandas, scikit-learn, matplotlib) + Tableau.

---

## Executive Summary (TL;DR)

- **Method:** RFM features → scaling/log → **K-Means** validated with Elbow & Silhouette (diagram + score).
- **Segments:** Human-readable labels mapped from clusters (VIP Loyal, At-Risk High-Value, Promising New, Dormant).
- **Key finding:** Revenue is concentrated—one cohort over-indexes in revenue vs size; another under-indexes and shows longer recency (prime winback).
- **Actions:**  
  • **At-Risk** → targeted winback in the categories they actually buy.  
  • **VIP Loyal** → perks/early access (avoid broad discounts; protect margin).  
- **Impact:** Modeled **incremental profit** for Low/Base/High lift scenarios; sensitivity and a targeting curve included.
- **Limits:** Lift & cost are modeled, not causal. A/B test plan included.

---

## Data

- **Source:** *dunnhumby – The Complete Journey* (U.S. grocery retail, public).  
- **Grain:** Line-item transactions consolidated to **household-level RFM**.  
- **Processed files included in repo:**
  - `data/processed/rfm_snapshot.csv`
  - `data/processed/df_with_segments.csv`
  - `data/processed/segment_profile.csv`
  - Tableau extracts in `tableau/` (see **Deliverables**)

> Raw CSVs are intentionally **excluded** from Git to keep the repo lightweight and compliant.

---

## How to Run (Reproduce Locally)

```bash
python -m venv .venv
source .venv/bin/activate               # Windows: .\.venv\Scripts\activate
pip install -r requirements.txt

# Place raw dunnhumby CSVs into data/raw/

# Run in order:
# 1) notebooks/01_data_prep.ipynb
# 2) notebooks/02_rfm_kmeans.ipynb
# 3) notebooks/03_reporting_roi.ipynb

# Optional static report:
jupyter nbconvert --to html notebooks/03_reporting_roi.ipynb --output reports/ROI_Report.html
```

---

# Approach

### RFM build (DAY-based recency)
- Compute:
  - `recency_days = max(DAY) − last_day(household)`
  - `frequency = distinct baskets per household`
  - `monetary = total spend ($) per household`
- Apply `log1p` to **Frequency** and **Monetary** to reduce heavy tails.
- Standardize features before K-Means.

### K selection
- Evaluate **Elbow (inertia)** and **Silhouette** across a sensible K range.
- Choose K by silhouette quality **and** business interpretability.

### Fit & label
- Train **K-Means** on standardized RFM features.
- Profile clusters (size, median R/F/M, total revenue).
- Map clusters to concise, human-readable segment names.

### Validation
- Plot a **silhouette diagram** to check within-cluster cohesion and between-cluster separation.

### Business visuals
- **Size vs Revenue share** (concentration)
- **Recency distribution by segment** (loyalty vs risk)
- **Cluster separation** (log-scaled axes; stakeholder-friendly labels)
- **Department mix by segment** (what they buy)

### ROI modeling
- Estimate baseline **30-day conversion** per household via **Poisson** from observed order rate  
  *(fallback: recency-based proxy if needed)*.
- Model segment-level **Low / Base / High** relative lift, **per-target cost**, and **blended margin** → **incremental profit**.
- Add a **sensitivity heatmap** (lift × cost) and a **targeting curve** (rank households by expected profit; cap coverage).

### Tableau storyboard
- One page: **Overview → Segment Health → Category Mix → ROI** (with a scenario parameter).

---

## Results (selected visuals)

**Cluster size vs Revenue share**  
![size-vs-revenue](outputs/cluster_size_vs_revenue_share.png)

**Recency (days) by segment**  
![recency](outputs/cluster_recency_box.png)

**Incremental profit — Base scenario**  
![roi-base](outputs/roi_incremental_profit_base.png)

**Sensitivity — lift × cost (example segment)**  
![roi-sens](outputs/roi_sensitivity_VIP_Loyal.png)

**Targeting curve — stop where returns flatten**  
![target-curve](outputs/targeting_curve_At-Risk_High-Value.png)

---

## Deliverables

- **Tableau storyboard (one-pager):**  
  `tableau/Customer_Segmentation_Story.twbx`

- **Tableau data extracts:**
  - `tableau/customer_segmentation.csv` — household + segment tags  
  - `tableau/segment_kpis.csv` — size, orders, revenue, AOV, baseline conversion  
  - `tableau/segment_roi_sensitivity.csv` — incremental profit by {low, base, high}  
  - *(optional)* `tableau/dept_mix.csv` — spend by segment × department  
  - *(optional)* `tableau/targeting_curve_points.csv` — line points for targeting curve

---

## Interpretation Guide

**Over-/Under-Index**  
`Revenue Over-Index = Revenue Share % − Customer Share %`  
Positive → outsized revenue per household; Negative → many households but low revenue density.

**Recency health**  
Lower median recency = more active; long tails suggest churn risk → winback.

**ROI & sensitivity**  
Prioritize segments where **incremental profit** is robust across realistic lift/cost ranges. Avoid blanket discounts for VIP cohorts.

**Targeting curve**  
Don’t “spray & pray.” Target the top X% by expected profit; stop where the curve plateaus.

---

## Methodology & Validity

- **Why K-Means?** Fast, simple, interpretable. With scaling/log it performs well on heavy-tailed retail behavior.  
- **Checks:** Elbow, average Silhouette, and a silhouette diagram.  
- **Assumptions:** Lift, margin, and cost are assumptions; baseline conversion estimated from historical rate.  
- **Not causal:** ROI is modeled; confirm with an experiment.

---

## A/B Test Outline (to validate lift)

- **Metric:** 30-day conversion (primary). Guardrails: margin per send, unsubscribe rate.  
- **Design:** Randomized within target segment; fixed horizon; pre-declared success criteria.  
- **Sample size:** computed in `03_reporting_roi.ipynb` (two-proportion test; α=0.05, power=0.80).  
- **Rollout:** Start with the top N% from the targeting curve; expand if results are robust.

---

## Setup & Requirements

- **Python** 3.10+ (tested)

Install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .\.venv\Scripts\activate
pip install -r requirements.txt
```
- **Requirement**
  - pandas

  - numpy

  - scikit-learn

  - matplotlib

  - scipy

  - jupyter

---

## Known Limitations & Next Steps

- **Data coverage.** Demographics/coupon data may be partial; insights emphasize behavioral RFM.
- **Segmentation strength.** If silhouettes are weak, treat segments as **operational cohorts**, not hard personas.
- **Future improvements.**
  - Category-aware features (share-of-wallet ratios).
  - CLV modeling (BG/NBD + Gamma-Gamma) for forward-looking value.
  - Uplift modeling after experiments to target treatment-responsive households.

---

## Contact

**Toan Le**  
- 📧 Email: [nguyenphutoanle@gmail.com](mailto:nguyenphutoanle@gmail.com?subject=Customer%20Segmentation%20%26%20ROI%20Playbooks%20%28dunnhumby%29%20%F0%9F%93%8A)
- 💼 LinkedIn: https://www.linkedin.com/in/toanle02/  
- 🧑‍💻 GitHub: https://github.com/Twon02  

> Questions about this project? Please open an **Issue** in this repo instead of emailing—this keeps discussion transparent and searchable.

*This project is for educational/portfolio use only — not investment advice.*